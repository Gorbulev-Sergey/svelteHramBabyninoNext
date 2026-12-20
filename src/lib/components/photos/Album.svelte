<script lang="ts">
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import { Album, type IAlbum } from '#lib/models/photos/Album';
	import type { Snippet } from 'svelte';

	interface IProps {
		uid: string;
		album: IAlbum;
		children?: Snippet;
	}

	let { uid = '', album = Album(), children }: IProps = $props();
	let hoverEffect = $state('bg-20');
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
	id={uid}
	class="img-fluid rounded-3 d-flex flex-column-reverse h-100 border-light"
	style="background-image: url({album.cover});
				background-repeat: no-repeat; background-position: center; background-size: cover; min-height:16em; cursor:pointer;"
	onclick={() => {
		if (uid != '' && album.photos.length > 0) {
			goto(`/fullscreen/photos/${uid}?returnTo=${page.url}#${uid}`);
		}
	}}
	onmousemove={() => (hoverEffect = 'bg-70')}
	onmouseleave={() => (hoverEffect = 'bg-20')}
>
	<div
		class="d-flex justify-content-between bg-1 bg-20 {hoverEffect} px-4 py-3 rounded-bottom-3"
		style="transition: background-color 0.7s ease;"
	>
		<div>
			<h5 class="mb-0">
				{album.title}
			</h5>
			<small class="">{album.description ? album.description : ''}</small>
		</div>
		<div class="d-flex flex-column align-items-end justify-content-between small mt-1">
			{#if album.photos}
				<div class="badge">
					{album.photos.length} фото
				</div>
			{/if}
			{#if album.date}
				<div class="fg-danger text-nowrap">
					{new Date(album.date).toLocaleDateString('ru-ru', {
						day: 'numeric',
						month: 'long',
						year: 'numeric'
					})}
				</div>
			{/if}
		</div>
	</div>
	{@render children?.()}
</div>
