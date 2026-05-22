---
paths:
  - "**/*.vue"
---
# Vue

- `<script>` сверху, `<template>` снизу
- Пустая строка между соседними HTML-блоками
- `defineProps<Type>()`, `defineEmits<Type>()`, `defineSlots<Type>()` — всегда с TypeScript generic
- `const { ... } = defineProps<Type>()` — деструктуризация, без `const props =`
- Роуты вынесены в константы, не хардкод строк
- Все тексты через i18n, кроме имён собственных и символов (валюты, единицы измерения, бренды)
- Логика в компонентах, страницы минимальны
- Не создавать файлы-обёртки для re-export
- Стрелочные функции в обработчиках с on-префиксом: `const onSubmit = async () => {}`
- Emit events в kebab-case: `@close-button-click`
- Три состояния в шаблоне: `v-if="pending"` → `v-else-if="!items.length"` → `v-else`
- `v-if`/`v-else`, не `v-show`
- `ref()` для примитивов, `shallowRef()` для сложных объектов
- `<style scoped>` только для анимаций (@keyframes), всё остальное через Tailwind
- Не использовать `v-html` без санитизации — XSS
- Семантический HTML: `<nav>`, `<main>`, `<section>`, `<header>`, `<footer>` — не div-спагетти
- Картинки: явные `width`/`height`, `loading="lazy"` для below-the-fold, формат WebP/AVIF
- При добавлении картинок — конвертировать в WebP без сжатия и потери качества
