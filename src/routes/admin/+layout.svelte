<script lang="ts">
	import Container from '#lib/components/admin/Container.svelte';
	import IsAuth from '#lib/components/IsAuth.svelte';
	import { onAuthStateChanged } from 'firebase/auth';
	import { onValue, ref } from 'firebase/database';
	import { onMount, type Snippet } from 'svelte';
	import { goto } from '$app/navigation';
	import { SETTINGS } from '#lib/settings/settings.svelte.ts';
	import { auth, db } from '#lib/settings/firebase.js';
	import type { IUser } from '#lib/models/admin/User.ts';

	interface IProps {
		children: Snippet;
	}

	interface IRoute {
		url: string;
		title: string;
		icon?: string;
	}

	let routesLeft: IRoute[] = [
		{
			url: '/admin/posts',
			title: 'Публикации',
			icon: 'fa-regular fa-newspaper'
		},
		{
			url: '/admin/schedule',
			title: 'Расписание',
			icon: 'fa-regular fa-calendar-days'
		},
		{
			url: '/admin/photos',
			title: 'Фотографии',
			icon: 'fa-regular fa-images'
		},
		{
			url: '/admin/tags',
			title: 'Теги',
			icon: 'fa-solid fa-tags'
		},
		{
			url: '/admin/contacts',
			title: 'Контакты',
			icon: 'fa-regular fa-id-card'
		},
		{
			url: '/admin/vkalbums',
			title: 'ВК альбомы',
			icon: 'fa-solid fa-images'
		},
		{
			url: '/admin/storage',
			title: 'Хранилище firestore',
			icon: 'fa-solid fa-gift'
		},

		{
			url: '/admin/vkvideo',
			title: 'ВК видео',
			icon: 'fa-brands fa-vk'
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
	let isCurrentUserAdmin = $state(false);
	let activeRoute: IRoute = $state(routesLeft[0]);

	let { children }: IProps = $props();

	let changeTheme = (th: string, isSystem: boolean) => {
		if (!isSystem) {
			SETTINGS.theme.theme = th;
			SETTINGS.theme.isSystem = false;
			localStorage.setItem('theme', SETTINGS.theme.theme);
			localStorage.setItem('SETTINGS.theme.isSystem', 'false');
		} else {
			// Определяем и переключаем светлую/тёмную тему
			if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
				SETTINGS.theme.theme = 'dark';
			} else {
				SETTINGS.theme.theme = 'light';
			}
			SETTINGS.theme.isSystem = true;
			localStorage.setItem('theme', SETTINGS.theme.theme);
			localStorage.setItem('SETTINGS.theme.isSystem', 'true');
		}
	};

	// onMount(async () => {
	// 	// Работаем с темой
	// 	if (localStorage.getItem('SETTINGS.theme.isSystem') == 'true') {
	// 		SETTINGS.theme.isSystem = true;
	// 		// Устанавливаем прослушиватель на изменение темы в системе
	// 		window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (event) => {
	// 			if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
	// 				SETTINGS.theme.theme = 'dark';
	// 			} else {
	// 				SETTINGS.theme.theme = 'light';
	// 			}
	// 			localStorage.setItem('theme', SETTINGS.theme.theme);
	// 		});
	// 	} else {
	// 		SETTINGS.theme.isSystem = false;
	// 	}

	// 	// Работаем с компактным/полным размером админ-панели
	// 	if (!localStorage.getItem('SETTINGS.ADMIN.isCompactMode'))
	// 		localStorage.setItem('SETTINGS.ADMIN.isCompactMode', String(SETTINGS.ADMIN.sidebar.isOpen));
	// 	else
	// 		SETTINGS.ADMIN.sidebar.isOpen =
	// 			localStorage.getItem('SETTINGS.ADMIN.isCompactMode') === 'true';

	// 	// Работаем с количеством колонок постов
	// 	if (!localStorage.getItem('SETTINGS.ADMIN.posts.columns.now'))
	// 		localStorage.setItem(
	// 			'SETTINGS.ADMIN.posts.columns.now',
	// 			String(SETTINGS.ADMIN.posts.columns.now)
	// 		);
	// 	else
	// 		SETTINGS.ADMIN.posts.columns.now = Number(
	// 			localStorage.getItem('SETTINGS.ADMIN.posts.columns.now')
	// 		);
	// 	// Работаем с количеством колонок альбомов
	// 	if (!localStorage.getItem('SETTINGS.ADMIN.albums.columns.now'))
	// 		localStorage.setItem(
	// 			'SETTINGS.ADMIN.albums.columns.now',
	// 			String(SETTINGS.ADMIN.albums.columns.now)
	// 		);
	// 	else
	// 		SETTINGS.ADMIN.albums.columns.now = Number(
	// 			localStorage.getItem('SETTINGS.ADMIN.albums.columns.now')
	// 		);
	// 	// Работаем с количеством колонок фотографий на странице хранилища
	// 	if (!localStorage.getItem('SETTINGS.ADMIN.albums.columns.now'))
	// 		localStorage.setItem(
	// 			'SETTINGS.ADMIN.albums.columns.now',
	// 			String(SETTINGS.ADMIN.albums.columns.now)
	// 		);
	// 	else
	// 		SETTINGS.ADMIN.albums.step = Number(
	// 			localStorage.getItem('SETTINGS.ADMIN.albums.columns.now')
	// 		);
	// });

	// let isButtonOnTopShow = $state(false);
	// window.addEventListener('scroll', () => {
	// 	if (window.scrollY > 10) {
	// 		isButtonOnTopShow = true;
	// 	} else {
	// 		isButtonOnTopShow = false;
	// 	}
	// });
</script>

{@render children?.()}
