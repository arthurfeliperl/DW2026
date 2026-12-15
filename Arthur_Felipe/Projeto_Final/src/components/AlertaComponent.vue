<template>
  <div v-if="mensagem" class="alert" :class="`alert-${tipo}`" role="alert">{{ mensagem }}</div>
</template>

<script>
export default {
  name: "AlertaComponent",
  props: {
    tipo: { type: String, default: "success" }, // success, warning ou danger
    mensagem: { type: String, default: "" },
  },
};
</script>
