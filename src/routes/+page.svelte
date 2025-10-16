<script lang="ts">
	import { Canvas, extend } from '@threlte/core';
	import { Grid } from '@threlte/extras';
	import * as THREE from 'three/webgpu';
	import Scene from '$components/Scene.svelte';

	extend(THREE);
	const background = 'green';
</script>

<div>
	<Canvas
		createRenderer={(canvas) => {
			return new THREE.WebGPURenderer({
				canvas,
				antialias: true,
				forceWebGL: false
			});
		}}
	>
		<Scene />
	</Canvas>
</div>

<style>
	div {
		position: absolute;
		height: 100%;
		width: 100%;
	}
</style>
