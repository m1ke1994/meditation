<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

const diceContainer = ref(null)

const guideLinks = [
  'Александр Филамов',
  'Стоимость игры',
  'Ученик Омкара',
  'Игра Лила на день рождение',
  'Отзывы',
]

const gameLinks = [
  'Лила простыми словами',
  'Что нужно для игры Лила?',
  'Правила игры Лила',
  'Пространство внутреннего движения',
]

const contactLinks = [
  'WhatsApp',
  'Telegram',
  'Записаться на игру',
]

const modelUrl = '/models/dice.glb'

let scene
let camera
let renderer
let diceModel
let resizeObserver
let animationFrameId = 0

const centerAndScaleModel = (model) => {
  const box = new THREE.Box3().setFromObject(model)
  const size = box.getSize(new THREE.Vector3())
  const center = box.getCenter(new THREE.Vector3())
  const maxAxis = Math.max(size.x, size.y, size.z) || 1

  model.position.sub(center)
  model.position.y += 0.7
  model.scale.setScalar(2 / maxAxis)
}

const resizeRenderer = () => {
  if (!renderer || !camera || !diceContainer.value) return

  const width = Math.max(diceContainer.value.clientWidth, 1)
  const height = Math.max(diceContainer.value.clientHeight, 1)

  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))
  renderer.setSize(width, height, false)
  camera.aspect = width / height
  camera.updateProjectionMatrix()
}

const disposeModel = (object) => {
  object.traverse((child) => {
    if (child.geometry) {
      child.geometry.dispose()
    }

    if (child.material) {
      const materials = Array.isArray(child.material) ? child.material : [child.material]

      materials.forEach((material) => {
        Object.values(material).forEach((value) => {
          if (value && typeof value.dispose === 'function') {
            value.dispose()
          }
        })
        material.dispose()
      })
    }
  })
}

const animate = () => {
  if (diceModel) {
    const time = performance.now() * 0.001

    diceModel.rotation.x = 0.35 + Math.sin(time * 0.7) * 0.08
    diceModel.rotation.y += 0.012
    diceModel.rotation.z = 0.08
  }

  renderer.render(scene, camera)
  animationFrameId = window.requestAnimationFrame(animate)
}

const initThree = () => {
  if (!diceContainer.value) return

  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(32, 1, 0.1, 100)
  camera.position.set(0, 0, 4.9)

  renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true })
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.setClearColor(0x000000, 0)
  renderer.domElement.className = 'block h-full w-full'
  renderer.domElement.setAttribute('aria-hidden', 'true')
  diceContainer.value.appendChild(renderer.domElement)

  const ambientLight = new THREE.AmbientLight(0xffffff, 1.9)
  const keyLight = new THREE.DirectionalLight(0xffffff, 2.3)
  const rimLight = new THREE.DirectionalLight(0xa7f3d0, 1.4)

  keyLight.position.set(2.2, 3, 4)
  rimLight.position.set(-2.8, 1.2, 2.4)
  scene.add(ambientLight, keyLight, rimLight)

  const loader = new GLTFLoader()
  loader.load(
    modelUrl,
    (gltf) => {
      diceModel = gltf.scene
      centerAndScaleModel(diceModel)
      diceModel.rotation.set(0.35, 0.55, 0.08)
      scene.add(diceModel)
    },
    undefined,
    (error) => {
      console.warn(`Не удалось загрузить 3D-модель кубика: ${modelUrl}`, error)
    },
  )

  resizeRenderer()
  resizeObserver = new ResizeObserver(resizeRenderer)
  resizeObserver.observe(diceContainer.value)
  window.addEventListener('resize', resizeRenderer)

  animate()
}

onMounted(initThree)

onBeforeUnmount(() => {
  window.removeEventListener('resize', resizeRenderer)

  if (animationFrameId) {
    window.cancelAnimationFrame(animationFrameId)
  }

  if (resizeObserver) {
    resizeObserver.disconnect()
  }

  if (diceModel) {
    disposeModel(diceModel)
    scene.remove(diceModel)
  }

  if (renderer) {
    renderer.dispose()
    renderer.forceContextLoss()

    if (renderer.domElement.parentNode) {
      renderer.domElement.parentNode.removeChild(renderer.domElement)
    }
  }
})
</script>

<template>
  <footer class="relative overflow-hidden border-t border-white/10 bg-[linear-gradient(115deg,#08798b_0%,#047382_42%,#046876_68%,#075866_100%)] text-stone-100">
    <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_16%_0%,rgba(167,243,208,0.2),transparent_32%),linear-gradient(180deg,rgba(255,255,255,0.08),rgba(0,42,48,0.18))]" />
    <div class="pointer-events-none absolute inset-x-0 bottom-0 h-7 bg-[linear-gradient(180deg,transparent,rgba(2,32,38,0.52))]" />

    <div class="relative mx-auto max-w-[1280px] px-6 py-10 md:px-8 md:py-12">
      <div class="grid gap-9 sm:grid-cols-2 lg:grid-cols-4 lg:gap-10">
        <div class="space-y-5">
          <RouterLink
            to="/"
            class="inline-flex items-center gap-2 text-sm font-semibold uppercase leading-none tracking-[0.22em] text-white"
            aria-label="Лила Москва"
          >
            <span>ЛИЛА</span>
            <span
              ref="diceContainer"
              class="relative -my-4 flex h-14 w-14 shrink-0 items-center justify-center overflow-visible md:h-16 md:w-16"
              role="img"
              aria-label="3D кубик"
            />
            <span>МОСКВА</span>
          </RouterLink>

          <div class="space-y-2 text-sm leading-6 text-stone-200/78">
            <p>© 2025 All rights reserved.</p>
            <a href="#" class="inline-block transition hover:text-white hover:drop-shadow-[0_0_12px_rgba(255,255,255,0.22)]">
              RuTube @ИграЛилавМоскве
            </a>
          </div>
        </div>

        <div>
          <h2 class="mb-4 text-xs font-semibold uppercase tracking-[0.22em] text-white/70">
            ПРОВОДНИК ЛИЛЫ
          </h2>
          <nav class="flex flex-col gap-2.5 text-sm text-stone-200/78">
            <a
              v-for="item in guideLinks"
              :key="item"
              href="#"
              class="transition hover:translate-x-0.5 hover:text-white"
            >
              {{ item }}
            </a>
          </nav>
        </div>

        <div>
          <h2 class="mb-4 text-xs font-semibold uppercase tracking-[0.22em] text-white/70">
            О ИГРЕ
          </h2>
          <nav class="flex flex-col gap-2.5 text-sm text-stone-200/78">
            <a
              v-for="item in gameLinks"
              :key="item"
              href="#"
              class="transition hover:translate-x-0.5 hover:text-white"
            >
              {{ item }}
            </a>
          </nav>
        </div>

        <div>
          <h2 class="mb-4 text-xs font-semibold uppercase tracking-[0.22em] text-white/70">
            КОНТАКТЫ
          </h2>
          <nav class="flex flex-col gap-2.5 text-sm text-stone-200/78">
            <a
              v-for="item in contactLinks"
              :key="item"
              href="#"
              class="transition hover:translate-x-0.5 hover:text-white"
            >
              {{ item }}
            </a>
          </nav>
        </div>
      </div>

      <div class="mt-9 border-t border-white/10 pt-5 text-sm leading-6 text-stone-200/68">
        Игра Лила в Москве — путь к ясности через честный диалог с собой.
      </div>
    </div>
  </footer>
</template>
