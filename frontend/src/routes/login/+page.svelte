<script lang="ts">
	import AuthHeading from '#lib/components/auth/auth-heading.svelte';
	import AuthTile from '#lib/components/auth/auth-tile.svelte';
	import {
		alternativeSignInHref,
		authPrimaryClass,
		authQuietClass,
		focusPrimary,
		goToRedirect,
		isPasskeyPromptClosed,
		successHold,
		takingYouMessage
	} from '#lib/components/auth/auth-util.ts';
	import SignInWrapper from '#lib/components/login-wrapper.svelte';
	import { Button } from '@pocket-id/ui/button';
	import { m } from '#lib/paraglide/messages.js';
	import WebAuthnService from '#lib/services/webauthn-service.ts';
	import appConfigStore from '#lib/stores/application-configuration-store.ts';
	import { keepSignedIn } from '#lib/stores/keep-signed-in-store.svelte.ts';
	import userStore from '#lib/stores/user-store.ts';
	import { getWebauthnErrorMessage } from '#lib/utils/error-util.ts';
	import { cssMs } from '#lib/utils/style.ts';
	import { browserSupportsWebAuthn, startAuthentication } from '@simplewebauthn/browser';
	import { fade } from 'svelte/transition';
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import { emailedLoginCode } from '#lib/components/auth/auth-util.ts';
	import CodeLine from '#lib/components/auth/code-line.svelte';
	import { Input } from '@pocket-id/ui/input';
	import { Label } from '@pocket-id/ui/label';
	import UserService from '#lib/services/user-service.ts';
	import { getAxiosErrorMessage } from '#lib/utils/error-util.ts';
	import { preventDefault } from '#lib/utils/event-util.ts';
	import { createForm } from '#lib/utils/form-util.ts';
	import { emailSchema } from '#lib/utils/zod-util.ts';
	import { z } from 'zod/v4';

	let { data } = $props();

	const webauthnService = new WebAuthnService();

	let isLoading = $state(false);
	let success = $state(false);
	let failure: { message: string; closed: boolean } | undefined = $state();

	// A browser without WebAuthn can never finish a passkey sign-in, so the page points to the other ways right away
	const passkeysSupported = browserSupportsWebAuthn();

	// The admin can offer login codes by email right on this page, below the passkey button
	const emailOnPage = $derived(
		$appConfigStore.emailLoginCodes !== 'disabled' &&
			$appConfigStore.emailLoginCodesPlacement === 'signInPage'
	);

	const userService = new UserService();
	const { inputs: emailInputs, ...emailForm } = createForm(
		z.object({ email: emailSchema(m.auth_enter_a_full_email_address()) }),
		{ email: emailedLoginCode.sentTo }
	);
	let isEmailLoading = $state(false);
	let emailError: string | undefined = $state();

	async function requestEmail() {
		const values = emailForm.validate();
		if (!values) return;
		isEmailLoading = true;
		emailError = undefined;
		try {
			// The email page leaves the redirect out when there is none, so the code page decides where to go
			await userService.requestOneTimeAccessEmailAsUnauthenticatedUser(
				values.email,
				page.url.searchParams.get('redirect') || undefined
			);
			emailedLoginCode.sentTo = values.email;
			await goto('/login/alternative/code' + page.url.search);
		} catch (e) {
			emailError = getAxiosErrorMessage(e);
		}
		isEmailLoading = false;
	}

	async function authenticate() {
		failure = undefined;
		isLoading = true;
		try {
			const loginOptions = await webauthnService.getLoginOptions();
			const authResponse = await startAuthentication({ optionsJSON: loginOptions });
			const user = await webauthnService.finishLogin(authResponse);

			await keepSignedIn.ask();
			await userStore.setUser(user);
			success = true;
			await successHold();
			await goToRedirect(data.redirect);
		} catch (e) {
			failure = { message: getWebauthnErrorMessage(e), closed: isPasskeyPromptClosed(e) };
		}
		isLoading = false;
	}
</script>

<svelte:head>
	<title>{m.sign_in()}</title>
</svelte:head>

{#snippet emailSignIn()}
	{#if passkeysSupported}
		<div class="text-muted-foreground flex w-full items-center gap-3 text-sm" aria-hidden="true">
			<span class="bg-border h-px flex-1"></span>
			{m.auth_or()}
			<span class="bg-border h-px flex-1"></span>
		</div>
	{/if}
	<form onsubmit={preventDefault(requestEmail)} class="flex w-full flex-col" novalidate>
		<Label for="email" class="mb-2">{m.email_address()}</Label>
		<Input
			id="email"
			type="email"
			autocomplete="email"
			class="h-(--h-xl)"
			bind:value={$emailInputs.email.value}
			oninput={() => ($emailInputs.email.error = null)}
			aria-invalid={!!$emailInputs.email.error}
			aria-describedby="email-line"
		/>
		<CodeLine id="email-line" tone={$emailInputs.email.error ? 'error' : undefined}>
			{$emailInputs.email.error}
		</CodeLine>
		<Button
			type="submit"
			variant={passkeysSupported ? 'secondary' : 'default'}
			class={authPrimaryClass}
			isLoading={isEmailLoading}
		>
			{m.auth_email_me_a_sign_in_link()}
		</Button>
	</form>
{/snippet}

<SignInWrapper>
	<AuthTile {success} error={!!failure || !passkeysSupported} />
	<AuthHeading
		title={success
			? m.auth_signed_in()
			: m.sign_in_to_appname({ appName: $appConfigStore.appName })}
	>
		{#if success}
			{takingYouMessage(data.redirect)}
		{:else if !passkeysSupported}
			{m.auth_passkeys_not_supported()}
		{:else if failure}
			{failure.closed ? m.auth_passkey_prompt_closed() : failure.message}
		{:else if emailError}
			{emailError}
		{:else if $appConfigStore.allowUserSignups === 'open'}
			{m.auth_new_here()}
			<a href="/signup" class="inline-link">{m.auth_create_an_account()}</a>
		{:else}
			{m.auth_confirm_its_you_to_continue()}
		{/if}
	</AuthHeading>
	{#if !success}
		<div class="flex flex-col items-center gap-3" out:fade={{ duration: cssMs('--dur-fast') }}>
			{#if passkeysSupported}
				<Button {@attach focusPrimary} class={authPrimaryClass} {isLoading} onclick={authenticate}>
					{failure ? m.try_again() : m.auth_sign_in_with_passkey()}
				</Button>
				{#if emailOnPage}
					{@render emailSignIn()}
				{/if}
				<Button variant="link" class={authQuietClass} href={alternativeSignInHref()}>
					{m.auth_other_ways_to_sign_in()}
				</Button>
			{:else if emailOnPage}
				{@render emailSignIn()}
				<Button variant="link" class={authQuietClass} href={alternativeSignInHref()}>
					{m.auth_other_ways_to_sign_in()}
				</Button>
			{:else}
				<Button {@attach focusPrimary} class={authPrimaryClass} href={alternativeSignInHref()}>
					{m.auth_other_ways_to_sign_in()}
				</Button>
			{/if}
		</div>
	{/if}
</SignInWrapper>
