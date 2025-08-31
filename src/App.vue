<template>
  <form>
    <h1>Login Form</h1>
    <AppInput
        :type="'text'"
        :placeholder="'Your username'"
        :value="username"
        @input-change="changeUsername"
    />
    <br>
    <br>
    <AppInput
        :type="'text'"
        :placeholder="'Your password'"
        :value="password"
        @input-change="changePassword"
    />
    <br>
    <br>
    <button type="submit">Login</button>
  </form>
</template>

<script setup lang="ts">
import { type Ref, ref } from "vue";
import AppInput from "@/components/AppInput.vue";

const username: Ref<string> = ref('');
const password: Ref<string> = ref('');

function changeUsername(value: string) {
  username.value = value;
}

function changePassword(value: string) {
  password.value = value;
}
</script>

<style scoped>
form {
  text-align: center;
  margin: 2px;
}
</style>