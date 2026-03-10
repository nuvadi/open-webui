<script lang="ts">
	import DOMPurify from 'dompurify';
	import { marked } from 'marked';

	import { getBackendConfig } from '$lib/apis';
	import { getBranding, setBranding, uploadBrandingLogo } from '$lib/apis/configs';

	import { WEBUI_BASE_URL } from '$lib/constants';
	import { config, BRANDING } from '$lib/stores';
	import { onMount, getContext } from 'svelte';
	import { toast } from 'svelte-sonner';

	const i18n = getContext('i18n');

	export let saveHandler: Function;

	let brandingConfig = {
		name: '',
		logo_url: '',
		logo_dark_url: '',
		favicon_url: '',
		primary_color: '',
		login_footer: ''
	};

	let logoFileInput: HTMLInputElement;
	let logoDarkFileInput: HTMLInputElement;
	let faviconFileInput: HTMLInputElement;

	const uploadLogo = async (type: string, file: File) => {
		try {
			const res = await uploadBrandingLogo(localStorage.token, type, file);
			if (res?.url) {
				const urlWithCacheBust = `${res.url}?t=${Date.now()}`;
				if (type === 'logo') {
					brandingConfig.logo_url = urlWithCacheBust;
				} else if (type === 'logo_dark') {
					brandingConfig.logo_dark_url = urlWithCacheBust;
				} else if (type === 'favicon') {
					brandingConfig.favicon_url = urlWithCacheBust;
				}
				toast.success($i18n.t('Logo uploaded successfully'));
			}
		} catch (err) {
			toast.error(`${err}`);
		}
	};

	const updateHandler = async () => {
		try {
			const res = await setBranding(localStorage.token, brandingConfig);
			if (res) {
				BRANDING.set(res);
				await config.set(await getBackendConfig());
				saveHandler();
			} else {
				toast.error($i18n.t('Failed to update branding settings'));
			}
		} catch (err) {
			toast.error(`${err}`);
		}
	};

	onMount(async () => {
		try {
			const res = await getBranding(localStorage.token);
			if (res) {
				brandingConfig = res;
			}
		} catch (err) {
			console.error('Failed to load branding config:', err);
		}
	});
</script>

<form
	class="flex flex-col h-full justify-between text-sm"
	on:submit|preventDefault={() => {
		updateHandler();
	}}
>
	<div class="overflow-y-scroll pr-1.5 max-h-[28rem] lg:max-h-full scrollbar-hidden">
		<div class="mb-3.5">
			<div class="mt-0.5 mb-2.5 text-base font-medium">{$i18n.t('Branding')}</div>

			<hr class="border-gray-100/30 dark:border-gray-850/30 my-2" />

			<!-- App Name -->
			<div class="mb-4">
				<div class="flex w-full justify-between items-center">
					<div class="text-xs font-medium">{$i18n.t('Application Name')}</div>
				</div>
				<div class="mt-1">
					<input
						class="w-full rounded-lg py-2 px-4 text-sm bg-gray-50 dark:text-gray-300 dark:bg-gray-850 outline-hidden"
						type="text"
						placeholder="Open WebUI"
						bind:value={brandingConfig.name}
					/>
					<div class="mt-1 text-xs text-gray-500">
						{$i18n.t('Leave empty to use the default name')}
					</div>
				</div>
			</div>

			<!-- Logo (Light Mode) -->
			<div class="mb-4">
				<div class="flex w-full justify-between items-center">
					<div class="text-xs font-medium">{$i18n.t('Logo (Light Mode)')}</div>
					{#if brandingConfig.logo_url}
						<button
							class="text-xs text-red-500 hover:text-red-700"
							type="button"
							on:click={() => {
								brandingConfig.logo_url = '';
							}}
						>
							{$i18n.t('Reset')}
						</button>
					{/if}
				</div>
				<div class="mt-1 flex items-center gap-3">
					<div class="shrink-0 size-12 rounded-lg bg-gray-100 dark:bg-gray-850 flex items-center justify-center overflow-hidden">
						{#if brandingConfig.logo_url}
							<img
								src={brandingConfig.logo_url}
								alt="Logo"
								class="size-10 object-contain"
							/>
						{:else}
							<img
								src="{WEBUI_BASE_URL}/static/favicon.png"
								alt="Default logo"
								class="size-10 object-contain opacity-50"
							/>
						{/if}
					</div>
					<input
						bind:this={logoFileInput}
						type="file"
						accept="image/*"
						class="hidden"
						on:change={async (e) => {
							const file = e.target?.files?.[0];
							if (file) {
								await uploadLogo('logo', file);
							}
						}}
					/>
					<button
						class="text-xs px-3 py-1.5 rounded-lg bg-gray-50 hover:bg-gray-100 dark:bg-gray-850 dark:hover:bg-gray-800 transition"
						type="button"
						on:click={() => logoFileInput?.click()}
					>
						{$i18n.t('Upload')}
					</button>
				</div>
			</div>

			<!-- Logo (Dark Mode) -->
			<div class="mb-4">
				<div class="flex w-full justify-between items-center">
					<div class="text-xs font-medium">{$i18n.t('Logo (Dark Mode)')}</div>
					{#if brandingConfig.logo_dark_url}
						<button
							class="text-xs text-red-500 hover:text-red-700"
							type="button"
							on:click={() => {
								brandingConfig.logo_dark_url = '';
							}}
						>
							{$i18n.t('Reset')}
						</button>
					{/if}
				</div>
				<div class="mt-1 flex items-center gap-3">
					<div class="shrink-0 size-12 rounded-lg bg-gray-800 flex items-center justify-center overflow-hidden">
						{#if brandingConfig.logo_dark_url}
							<img
								src={brandingConfig.logo_dark_url}
								alt="Logo Dark"
								class="size-10 object-contain"
							/>
						{:else}
							<img
								src="{WEBUI_BASE_URL}/static/favicon.png"
								alt="Default logo"
								class="size-10 object-contain opacity-50"
							/>
						{/if}
					</div>
					<input
						bind:this={logoDarkFileInput}
						type="file"
						accept="image/*"
						class="hidden"
						on:change={async (e) => {
							const file = e.target?.files?.[0];
							if (file) {
								await uploadLogo('logo_dark', file);
							}
						}}
					/>
					<button
						class="text-xs px-3 py-1.5 rounded-lg bg-gray-50 hover:bg-gray-100 dark:bg-gray-850 dark:hover:bg-gray-800 transition"
						type="button"
						on:click={() => logoDarkFileInput?.click()}
					>
						{$i18n.t('Upload')}
					</button>
				</div>
			</div>

			<!-- Favicon -->
			<div class="mb-4">
				<div class="flex w-full justify-between items-center">
					<div class="text-xs font-medium">{$i18n.t('Favicon')}</div>
					{#if brandingConfig.favicon_url}
						<button
							class="text-xs text-red-500 hover:text-red-700"
							type="button"
							on:click={() => {
								brandingConfig.favicon_url = '';
							}}
						>
							{$i18n.t('Reset')}
						</button>
					{/if}
				</div>
				<div class="mt-1 flex items-center gap-3">
					<div class="shrink-0 size-12 rounded-lg bg-gray-100 dark:bg-gray-850 flex items-center justify-center overflow-hidden">
						{#if brandingConfig.favicon_url}
							<img
								src={brandingConfig.favicon_url}
								alt="Favicon"
								class="size-8 object-contain"
							/>
						{:else}
							<img
								src="{WEBUI_BASE_URL}/static/favicon.png"
								alt="Default favicon"
								class="size-8 object-contain opacity-50"
							/>
						{/if}
					</div>
					<input
						bind:this={faviconFileInput}
						type="file"
						accept="image/*"
						class="hidden"
						on:change={async (e) => {
							const file = e.target?.files?.[0];
							if (file) {
								await uploadLogo('favicon', file);
							}
						}}
					/>
					<button
						class="text-xs px-3 py-1.5 rounded-lg bg-gray-50 hover:bg-gray-100 dark:bg-gray-850 dark:hover:bg-gray-800 transition"
						type="button"
						on:click={() => faviconFileInput?.click()}
					>
						{$i18n.t('Upload')}
					</button>
				</div>
				<div class="mt-1 text-xs text-gray-500">
					{$i18n.t('Recommended size: 256x256px. Used as browser tab icon.')}
				</div>
			</div>

			<!-- Primary Color -->
			<div class="mb-4">
				<div class="flex w-full justify-between items-center">
					<div class="text-xs font-medium">{$i18n.t('Primary Color')}</div>
					{#if brandingConfig.primary_color}
						<button
							class="text-xs text-red-500 hover:text-red-700"
							type="button"
							on:click={() => {
								brandingConfig.primary_color = '';
							}}
						>
							{$i18n.t('Reset')}
						</button>
					{/if}
				</div>
				<div class="mt-1 flex items-center gap-3">
					<input
						type="color"
						class="size-10 rounded-lg cursor-pointer border border-gray-200 dark:border-gray-700"
						bind:value={brandingConfig.primary_color}
					/>
					<input
						class="flex-1 rounded-lg py-2 px-4 text-sm bg-gray-50 dark:text-gray-300 dark:bg-gray-850 outline-hidden"
						type="text"
						placeholder="#3b82f6"
						bind:value={brandingConfig.primary_color}
					/>
				</div>
			</div>

			<!-- Login Footer -->
			<div class="mb-4">
				<div class="flex w-full justify-between items-center">
					<div class="text-xs font-medium">{$i18n.t('Login Footer')}</div>
				</div>
				<div class="mt-1">
					<textarea
						class="w-full rounded-lg py-2 px-4 text-sm bg-gray-50 dark:text-gray-300 dark:bg-gray-850 outline-hidden resize-y"
						rows="3"
						placeholder={$i18n.t('Supports Markdown. Shown on the login page.')}
						bind:value={brandingConfig.login_footer}
					/>
				</div>
				{#if brandingConfig.login_footer}
					<div class="mt-2 p-3 rounded-lg bg-gray-50 dark:bg-gray-850">
						<div class="text-xs text-gray-500 mb-1">{$i18n.t('Preview')}</div>
						<div class="text-[0.7rem] text-gray-500 dark:text-gray-400 marked">
							{@html DOMPurify.sanitize(marked(brandingConfig.login_footer))}
						</div>
					</div>
				{/if}
			</div>
		</div>
	</div>

	<div class="flex justify-end pt-3">
		<button
			class="px-3.5 py-1.5 text-sm font-medium bg-black hover:bg-gray-900 text-white dark:bg-white dark:text-black dark:hover:bg-gray-100 transition rounded-full"
			type="submit"
		>
			{$i18n.t('Save')}
		</button>
	</div>
</form>
