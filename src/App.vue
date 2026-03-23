<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const showMessage = ref(false)
const favoriteLang = ref('JavaScript')

const showData = () => {
  console.log('Имя:', name.value)
  console.log('Email:', email.value)
}
</script>

<template>
  <main class="page">
    <section class="card">
      <p class="eyebrow">Практическая работа</p>
      <h1>Форма регистрации</h1>
      <p class="subtitle">
        Поля ввода связаны через <code>v-model</code>, а выборы сразу отражаются в интерфейсе.
      </p>

      <form class="form" @submit.prevent="showData">
        <label class="field">
          <span>Ваше имя</span>
          <input v-model="name" type="text" placeholder="Введите имя" />
        </label>

        <label class="field">
          <span>Email</span>
          <input v-model="email" type="email" placeholder="Введите email" />
        </label>

        <button class="action" type="submit">Показать данные в консоли</button>

        <label class="toggle">
          <input v-model="showMessage" type="checkbox" />
          <span>Показать приветственное сообщение</span>
        </label>

        <p v-if="showMessage" class="message">
          Добро пожаловать, {{ name || 'гость' }}!
        </p>

        <fieldset class="languages">
          <legend>Любимый язык программирования</legend>

          <label class="option">
            <input v-model="favoriteLang" type="radio" value="JavaScript" />
            <span>JavaScript</span>
          </label>

          <label class="option">
            <input v-model="favoriteLang" type="radio" value="Python" />
            <span>Python</span>
          </label>

          <label class="option">
            <input v-model="favoriteLang" type="radio" value="Java" />
            <span>Java</span>
          </label>
        </fieldset>

        <p class="selected">Вы выбрали: <strong>{{ favoriteLang }}</strong></p>
      </form>
    </section>
  </main>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 32px 16px;
}

.card {
  width: min(100%, 640px);
  padding: 32px;
  border-radius: 28px;
  background:
    linear-gradient(135deg, rgba(255, 255, 255, 0.94), rgba(247, 242, 233, 0.98)),
    #ffffff;
  box-shadow: 0 24px 80px rgba(42, 32, 17, 0.14);
  border: 1px solid rgba(109, 80, 32, 0.14);
}

.eyebrow {
  margin: 0 0 8px;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #9a5b15;
}

h1 {
  margin: 0;
  font-size: clamp(2rem, 4vw, 2.8rem);
  line-height: 1.05;
  color: #2b1d0e;
}

.subtitle {
  margin: 14px 0 0;
  color: #5b4a35;
  line-height: 1.6;
}

code {
  padding: 2px 8px;
  border-radius: 999px;
  background: rgba(154, 91, 21, 0.1);
  color: #7d4306;
}

.form {
  margin-top: 28px;
  display: grid;
  gap: 18px;
}

.field,
.toggle,
.option {
  display: flex;
  align-items: center;
  gap: 12px;
}

.field {
  flex-direction: column;
  align-items: stretch;
}

.field span,
legend {
  font-weight: 700;
  color: #342516;
}

input[type='text'],
input[type='email'] {
  width: 100%;
  box-sizing: border-box;
  padding: 14px 16px;
  border: 1px solid #d7c3aa;
  border-radius: 16px;
  background: rgba(255, 252, 247, 0.95);
  color: #24180d;
  font: inherit;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    transform 0.2s ease;
}

input[type='text']:focus,
input[type='email']:focus {
  outline: none;
  border-color: #c97817;
  box-shadow: 0 0 0 4px rgba(201, 120, 23, 0.16);
  transform: translateY(-1px);
}

.action {
  border: 0;
  border-radius: 16px;
  padding: 14px 18px;
  font: inherit;
  font-weight: 700;
  color: #fffaf3;
  background: linear-gradient(135deg, #b66310, #d28127);
  cursor: pointer;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
  box-shadow: 0 14px 28px rgba(182, 99, 16, 0.22);
}

.action:hover {
  transform: translateY(-2px);
  box-shadow: 0 18px 34px rgba(182, 99, 16, 0.28);
}

.toggle {
  font-weight: 600;
  color: #463321;
}

.toggle input,
.option input {
  width: 18px;
  height: 18px;
  accent-color: #bb6a14;
}

.message,
.selected {
  margin: 0;
  padding: 14px 16px;
  border-radius: 16px;
}

.message {
  background: rgba(92, 161, 92, 0.14);
  color: #1f5b2b;
}

.languages {
  margin: 0;
  padding: 18px;
  border-radius: 20px;
  border: 1px solid #dcc7ae;
  background: rgba(255, 249, 240, 0.85);
  display: grid;
  gap: 12px;
}

.selected {
  background: rgba(187, 106, 20, 0.12);
  color: #6d4311;
}

@media (max-width: 640px) {
  .card {
    padding: 24px;
    border-radius: 22px;
  }
}
</style>
