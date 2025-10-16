<script lang="ts">
	import { T, useTask, useThrelte } from '@threlte/core'
	import { OrbitControls, interactivity, Grid } from '@threlte/extras'

	import * as THREE from 'three/webgpu'
	import {
		Fn,
		If,
		uniform,
		float,
		int,
		uv,
		mod,
		vec3,
		hash,
		shapeCircle,
		instancedArray,
		instanceIndex,
		type ShaderNodeObject
	} from 'three/tsl'

	import { browser } from '$app/environment'
	import { ceilPowerOfTwo } from 'three/src/math/MathUtils.js'

	interactivity()
	const { renderer, scene, camera, invalidate } = useThrelte()
	scene.background = new THREE.Color('#000000')

	if (browser) {
		const particleCount = 200_000

		const gravity = uniform(-0.00098)
		const bounce = uniform(0.8)
		const friction = uniform(0.99)
		const size = uniform(0.12)

		const clickPosition = uniform(new THREE.Vector3())

		let computeParticles

		let isOrbitControlsActive

		function init() {
			const positions = instancedArray(particleCount, 'vec3')
			const velocities = instancedArray(particleCount, 'vec3')
			const colors = instancedArray(particleCount, 'vec3')

			// compute

			const separation = 0.2
			const amount = Math.sqrt(particleCount)
			const offset = float(amount / 2)

			const computeInit = Fn(() => {
				const position = positions.element(instanceIndex)
				const color = colors.element(instanceIndex)

				const x = instanceIndex.mod(amount)
				const z = instanceIndex.div(amount)

				position.x = offset.sub(x).mul(separation)
				position.z = offset.sub(z).mul(separation)
				position.y = float(0.065)

				// Palette M&M'S colors palette has combination of 6 codes colors:
				// Red: HEX: #b11224, RGB: (177, 18, 36);
				// Yellow: HEX: #fff200, RGB: (255, 242, 0);
				// Blue: HEX: #2f9fd7, RGB: (47, 159, 215)
				// Green: HEX: #31ac55, RGB: (49, 172, 85);
				// Orange: HEX: #f26f22, RGB: (242, 111, 34);
				// Brown: HEX: #603a34, RGB: (96, 58, 52)
				// Reference: https://colorswall.com/palette/172
				// color.x = mod(instanceIndex, 1);

				color.x = hash(instanceIndex)
				color.y = hash(instanceIndex.add(2))
				// color.z = hash(instanceIndex.add(4));
				// const Twofiftysix = float(256)
				// color.x = float(47).div(Twofiftysix)
				// color.y = float(159).div(Twofiftysix)
				// color.z = float(215).div(Twofiftysix)
			})().compute(particleCount)

			renderer.computeAsync(computeInit)

			// compute update

			const computeUpdate = Fn(() => {
				const position: ShaderNodeObject<THREE.StorageArrayElementNode> =
					positions.element(instanceIndex)
				const velocity = velocities.element(instanceIndex)

				velocity.addAssign(vec3(0.0, gravity, 0.0))
				position.addAssign(velocity)

				velocity.mulAssign(friction)

				// floor

				If(position.y.lessThan(0), () => {
					position.y = int(0)
					velocity.y = velocity.y.negate().mul(bounce)

					// floor friction

					velocity.x = velocity.x.mul(0.9)
					velocity.z = velocity.z.mul(0.9)
				})
			})
			computeParticles = computeUpdate().compute(particleCount)

			// create particles
			const material = new THREE.SpriteNodeMaterial()
			material.colorNode = uv().mul(colors.element(instanceIndex))
			material.positionNode = positions.toAttribute()
			material.scaleNode = size
			material.opacityNode = shapeCircle()
			material.alphaToCoverage = true
			material.transparent = true

			const particles = new THREE.Sprite(material)
			particles.count = particleCount
			particles.frustumCulled = false
			scene.add(particles)

			//

			// Hit

			const computeHit = Fn(() => {
				const position = positions.element(instanceIndex)
				const velocity = velocities.element(instanceIndex)

				const dist = position.distance(clickPosition)
				const direction = position.sub(clickPosition).normalize()
				const distArea = float(3).sub(dist).max(0)

				const power = distArea.mul(0.01)
				const relativePower = power.mul(hash(instanceIndex).mul(1.5).add(0.5))

				velocity.assign(velocity.add(direction.mul(relativePower)))
			})().compute(particleCount)

			//

			const raycaster = new THREE.Raycaster()
			const pointer = new THREE.Vector2()
			const helper = new THREE.GridHelper(90, 45, 0x303030, 0x303030)
			scene.add(helper)

			const geometry = new THREE.PlaneGeometry(200, 200)
			geometry.rotateX(-Math.PI / 2)

			const plane = new THREE.Mesh(
				geometry,
				new THREE.MeshBasicMaterial({ color: 0xffff00, visible: false })
			)
			scene.add(plane)

			function onPointerMove(event: PointerEvent) {
				// if ( isOrbitControlsActive ) return;

				pointer.set(
					(event.clientX / window.innerWidth) * 2 - 1,
					-(event.clientY / window.innerHeight) * 2 + 1
				)

				raycaster.setFromCamera(pointer, $camera)

				const intersects = raycaster.intersectObject(plane, false)

				if (intersects.length > 0) {
					const { point } = intersects[0]

					// move to uniform
					console.log(point)
					clickPosition.value.copy(point)
					clickPosition.value.y = -1

					// compute
					console.log('calling computeHit')
					renderer.computeAsync(computeHit)
				}
			}

			renderer.domElement.addEventListener('pointermove', onPointerMove)
		} // init()

		async function animate() {
			await renderer.computeAsync(computeParticles)
			// renderer.resolveTimestampsAsync(THREE.TimestampQuery.COMPUTE)

			// await renderer.renderAsync(scene, camera)
			// renderer.resolveTimestampsAsync(THREE.TimestampQuery.RENDER)
		}
		init()
		animate()
	}
</script>

<T.PerspectiveCamera fov={50} near={0.1} far={1000} position={[0, 5, 20]} makeDefault>
	<OrbitControls
		enableDamping{true}
		minDistance{5}
		maxDistance{200}
		target={[0, -8, 0]}
		onchange={invalidate}
		touches={{
			ONE: null,
			TWO: THREE.TOUCH.DOLLY_PAN
		}}
	/>
</T.PerspectiveCamera>

<T.DirectionalLight intensity={3.4} />

<!-- 90, 45, 0x303030, 0x303030 -->
<!-- <Grid
			position.y={-0.01}
			gridSize={[20, 20]}
			cellSize={1}
			sectionThickness={0}
			cellColor="#303030"
			sectionColor="#303030"
			rotation.x={-Math.PI / 2}
		/> -->
