<script setup>
const processCards = [
  {
    icon: '01',
    title: 'Без спешки',
    text: 'Есть возможность проходить игру до полного прохождения.',
  },
  {
    icon: '02',
    title: 'С мастером игры',
    text: 'Глубокие практики Лилы простым и понятным языком.',
  },
  {
    icon: '03',
    title: 'Подберём дату',
    text: 'Удобные дата и время игры в группе или индивидуально.',
  },
  {
    icon: '04',
    title: 'Большое поле',
    text: 'Играющий перемещается по клеткам поля своими ногами.',
  },
]

const simpleCards = [
  {
    number: '01',
    title: 'Что такое Лила?',
    text: 'Лила — древняя трансформационная игра, где человек формулирует запрос и проходит путь по игровому полю. Каждый ход помогает посмотреть на ситуацию глубже и честнее.',
  },
  {
    number: '02',
    title: 'Как проходит игра?',
    text: 'Игрок движется по клеткам поля, а проводник помогает расшифровать значения состояний и связать их с реальной жизнью, вопросом или внутренним выбором.',
  },
  {
    number: '03',
    title: 'Для чего это нужно?',
    text: 'Игра помогает увидеть скрытые причины напряжения, найти опору, принять решение и почувствовать больше ясности в себе.',
  },
  {
    number: '04',
    title: 'Что вы получаете?',
    text: 'Не готовый совет, а пространство, где ответы рождаются внутри вас — спокойно, бережно и без давления.',
  },
]
</script>

<template>
  <section class="bg-white px-6 py-12 text-[#242424] md:px-8 md:py-16">
    <div class="mx-auto max-w-[1200px]">
 

      <div>
        <div class="mx-auto max-w-[760px] text-center">
          <p class="mb-4 text-xs font-medium uppercase tracking-[0.28em] text-black/45">
            Понятно и бережно
          </p>
          <h2 class="text-4xl font-semibold leading-tight tracking-[0.01em] text-[#20201d] sm:text-5xl md:text-6xl">
            Лила простыми словами
          </h2>
          <p class="mt-4 text-lg leading-8 text-stone-600 sm:text-xl sm:leading-9">
            Игра Лила — это не гадание и не случайный набор ходов. Это мягкий способ увидеть свои внутренние состояния, вопросы и повторяющиеся сценарии через игровое поле.
          </p>
        </div>

        <div class="mt-8 grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
          <article
            v-for="card in simpleCards"
            :key="card.number"
            class="group relative min-h-[280px] overflow-hidden rounded-2xl border border-black/10 bg-white p-6 shadow-sm transition duration-300 hover:-translate-y-1.5 hover:shadow-[0_24px_60px_rgba(0,0,0,0.1)]"
          >
            <div class="mb-6 flex items-center justify-between">
              <span class="text-xs font-semibold tracking-[0.22em] text-black/35">
                {{ card.number }}
              </span>
              <span class="h-2 w-2 rounded-full bg-teal-800/35 transition group-hover:bg-teal-800/70" />
            </div>

            <h3 class="text-xl font-semibold leading-7 text-[#24231f]">
              {{ card.title }}
            </h3>
            <p class="mt-4 text-base leading-7 text-stone-600">
              {{ card.text }}
            </p>
          </article>
        </div>
      </div>

      <div class="mt-10 md:mt-14">
        <div class="mx-auto max-w-[760px] text-center">
          <p class="text-xs font-medium uppercase tracking-[0.28em] text-black/45">
            Процесс
          </p>
          <h2 class="text-3xl font-semibold uppercase leading-tight tracking-[0.08em] text-[#20201d] sm:text-4xl md:text-5xl">
            КАК ПРОХОДИТ ЛИЛА?
          </h2>
        </div>

        <div class="mt-8 grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
          <article
            v-for="card in processCards"
            :key="card.title"
            class="group rounded-2xl border border-black/10 bg-white p-6 text-center shadow-sm transition duration-300 hover:-translate-y-1 hover:shadow-[0_22px_55px_rgba(0,0,0,0.09)]"
          >
            <div class="mx-auto mb-5 flex h-12 w-12 items-center justify-center rounded-full border border-black/10 bg-white text-xs font-semibold tracking-[0.18em] text-teal-800 shadow-sm">
              {{ card.icon }}
            </div>
            <h3 class="text-lg font-semibold leading-7 text-[#24231f]">
              {{ card.title }}
            </h3>
            <p class="mt-3 text-sm leading-6 text-stone-600">
              {{ card.text }}
            </p>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>
