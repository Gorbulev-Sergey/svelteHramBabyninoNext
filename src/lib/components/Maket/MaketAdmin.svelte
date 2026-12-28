<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import 'bootstrap/dist/css/bootstrap.min.css';
	import 'bootstrap-icons/font/bootstrap-icons.min.css';
	import { goto, refreshAll } from '$app/navigation';
	import { Toaster } from '@gorbulevsv/toaster';
	import type { Snippet } from 'svelte';
	import { SETTINGS } from '#lib/settings/settings.svelte.ts';
	import { auth } from '#lib/settings/firebase.js';
	import { logOutSession } from '#lib/remote/firebase-admin.remote.ts';
	import ButtonIcon from '../ButtonIcon.svelte';

	interface IRoute {
		title: string;
		url: string;
		icon?: string;
	}

	let routes: IRoute[] = [
		{
			url: '/admin/posts',
			title: 'Публикации',
			icon: '<i class="bi bi-newspaper"></i>'
		},
		{
			url: '/admin/schedule',
			title: 'Расписание',
			icon: '<i class="bi bi-calendar3"></i>'
		},
		{
			url: '/admin/photos',
			title: 'Фотографии',
			icon: '<i class="bi bi-image"></i>'
		},
		{
			url: '/admin/tags',
			title: 'Теги',
			icon: '<i class="bi bi-bookmarks"></i>'
		},
		{
			url: '/admin/contacts',
			title: 'Контакты',
			icon: '<i class="bi bi-person-vcard-fill"></i>'
		},
		{
			url: '/admin/vkalbums',
			title: 'ВК альбомы',
			icon: '<i class="bi bi-file-earmark-image"></i>'
		},
		{
			url: '/admin/storage',
			title: 'Хранилище firestore',
			icon: '<i class="bi bi-database"></i>'
		},

		{
			url: '/admin/vkvideo',
			title: 'ВК видео',
			icon: '<i class="bi bi-collection-play"></i>'
		}
	];
	let routesOnlyForAdmins: IRoute[] = [
		{
			url: '/admin/users',
			title: 'Пользователи',
			icon: 'fa-solid fa-users'
		},
		{
			url: '/admin/roles',
			title: 'Роли',
			icon: 'fa-solid fa-list-ol'
		}
	];
	let routesRight: IRoute[] = [
		{
			url: '/',
			title: 'На сайт',
			icon: 'fa-solid fa-right-from-bracket'
		}
	];

	function toggleTheme() {
		let theme = document.querySelector('[data-bs-theme]');
		theme?.setAttribute(
			'data-bs-theme',
			theme.getAttribute('data-bs-theme') == 'light' ? 'dark' : 'light'
		);
		cookieStore.set('theme', theme?.getAttribute('data-bs-theme') || 'light');
		refreshAll();
	}

	function toggleSidebar() {
		cookieStore.set('sidebar', String(!SETTINGS.ADMIN.sidebar.isOpen));
		SETTINGS.ADMIN.sidebar.isOpen = !SETTINGS.ADMIN.sidebar.isOpen;
		refreshAll();
	}

	interface IProps {
		breadCrumb?: Snippet;
		sub?: Snippet;
		medium?: Snippet;
		children?: Snippet;
		data?: any;
	}

	let { breadCrumb, sub, medium, children, data }: IProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Храм Вознесения Господня</title>
</svelte:head>

{#snippet mainNav()}
	{#each routes as route}
		<ButtonIcon
			text={route.title}
			icon={route.icon}
			href={route.url}
			isOpen={SETTINGS.ADMIN.sidebar.isOpen}
		/>
	{/each}
{/snippet}

{#snippet addNav()}
	<nav class="d-flex align-items-center gap-1">
		<button title="Тема" class="btn btn-sm rounded-3" onclick={toggleTheme}>
			<i class="bi bi-sun"></i>
		</button>
		<button
			title=""
			class="btn-icon btn-sm border-0 rounded-3"
			data-bs-toggle="menu"
			aria-expanded="false"
		>
			{#if data.user && data.user.picture}
				<span class="avatar avatar-xs">
					<img class="avatar-img rounded-3" src={data.user.picture} alt="" />
				</span>
			{:else}
				<i class="bi bi-person"></i>
			{/if}
		</button>
		<div class="menu border-0 shadow-sm rounded-3">
			{#if data.user}
				<a class="menu-item rounded-3" href="/admin/profile">Профиль</a>
			{/if}
			<button
				class="menu-item rounded-3"
				onclick={async () => {
					await auth.signOut();
					await logOutSession();
					await refreshAll();
					goto('/');
				}}
			>
				Выйти
			</button>
		</div>
	</nav>
{/snippet}

<div class="w-100">
	<aside
		bind:clientWidth={SETTINGS.ADMIN.sidebar.width}
		class="position-fixed light"
		style="height: {SETTINGS.ADMIN.sidebar.height}dvh;"
	>
		<div
			class="d-flex flex-column p-2 pt-1 light shadow-sm gap-1 h-100"
			style="backdrop-filter: blur(1em);"
		>
			<div class="d-flex align-items-center">
				{#if SETTINGS.ADMIN.sidebar.isOpen}
					<a class="btn bg-transparent rounded-3 text-uppercase text-start" href="/admin">
						<div class="w-100 fw-bold">Панель администратора</div>
					</a>
				{/if}
				<button
					title="Свернуть/Развернуть панель"
					class="btn btn-sm rounded-3 {SETTINGS.ADMIN.sidebar.isOpen
						? 'light'
						: 'btn-solid theme-secondary'}"
					onclick={() => toggleSidebar()}
				>
					<i class="bi bi-arrows-{SETTINGS.ADMIN.sidebar.isOpen ? 'collapse' : 'expand'}-vertical"
					></i>
				</button>
			</div>
			<div class="d-flex flex-column flex-wrap gap-1">
				<div class="d-flex flex-column gap-1 flex-wrap">
					{@render mainNav?.()}
				</div>
			</div>

			<div class="flex-grow-1 d-flex flex-column justify-content-end h-100">
				<div
					class="d-flex {SETTINGS.ADMIN.sidebar.isOpen
						? ''
						: 'flex-column'} align-items-center justify-content-between gap-1"
				>
					<ButtonIcon
						text="Вернуться на сайт"
						icon="<i class='bi bi-box-arrow-left'></i>"
						href="/"
						isOpen={SETTINGS.ADMIN.sidebar.isOpen}
						_class="{SETTINGS.ADMIN.sidebar.isOpen ? 'light' : 'btn-solid theme-secondary'} w-100"
					/>
				</div>
			</div>
		</div>
	</aside>
	<main class="flex-grow-1" style="margin-left: {SETTINGS.ADMIN.sidebar.width}px;">
		<div class="sticky-top px-4 pt-3 pb-1 bg-body w-100" style="margin-left: .25px;">
			<div class="d-flex align-items-center gap-1 w-100">
				<div class="d-flex align-items-center gap-2">
					{@render breadCrumb?.()}
				</div>
				<div class="flex-grow-1">
					{@render medium?.()}
				</div>
				{@render addNav?.()}
			</div>

			{#if sub}
				<div class="px-0 py-1">
					{@render sub?.()}
				</div>
			{/if}
		</div>

		<main class="px-4 pt-3 pb-9">
			{@render children?.()}
		</main>
	</main>
</div>

<Toaster />
