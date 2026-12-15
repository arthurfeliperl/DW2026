<template>
  <article class="card">
    <img :src="personagem.image" :alt="personagem.name" />
    <h2>{{ personagem.name }}</h2>
    <p>{{ status.icone }} {{ status.texto }}</p>
    <p>📍 {{ personagem.location.name }}</p>
  </article>
</template>

<script>
const STATUS = {
  Alive: { icone: "🟢", texto: "Vivo" },
  Dead: { icone: "💀", texto: "Morto" },
  unknown: { icone: "❔", texto: "Desconhecido" },
};

export default {
  name: "CharacterCard",
  props: {
    personagem: { type: Object, required: true },
  },
  computed: {
    status() {
      return STATUS[this.personagem.status] || STATUS.unknown;
    },
  },
};
</script>

<style scoped>
.card { background: #223243; border-radius: 12px; overflow: hidden; padding-bottom: 8px; }
img { width: 100%; display: block; }
h2 { font-size: 1.1rem; margin: 12px 8px; }
p { margin: 6px 8px; }
</style>
