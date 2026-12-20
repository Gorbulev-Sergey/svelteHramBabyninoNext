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
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
	id={uid}
	class="img-fluid rounded-3 d-flex flex-column-reverse h-100 hover-lift text-wrap"
	style="background-image: url({album.cover});
				background-repeat: no-repeat; background-position: center; background-size: cover; min-height:16em; cursor:pointer;"
	onclick={() => {
		if (uid != '' && album.photos.length > 0) {
			goto(`/fullscreen/photos/${uid}?returnTo=${page.url}#${uid}`);
		}
	}}
>
	<div
		class="d-flex flex-column bg-1 bg-20 px-4 py-3 rounded-bottom-3"
		style="transition: background-color 0.7s ease;"
	>
		<h5 class="w-100 mb-0">
			{album.title}
		</h5>
		<div class="d-flex align-items-end justify-content-between">
			<small class="">{album.description ? album.description : ''}</small>

			<div class="d-flex flex-column align-items-end justify-content-between small mt-1">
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
	</div>
	<div class="flex-grow-1 w-100">
		<div class="d-flex justify-content-end m-1">
			<div class="badge rounded-4 bg-1 bg-10">
				{album.photos.length} фото
			</div>
		</div>
		{@render children?.()}
	</div>
</div>
