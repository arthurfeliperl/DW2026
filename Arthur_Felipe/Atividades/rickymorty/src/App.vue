<template>
  <main>
    <h1>Rick and Morty</h1>

    <p v-if="carregando">Carregando...</p>
    <p v-else-if="erro">{{ erro }} <button @click="buscar">Tentar de novo</button></p>

    <template v-else>
      <section class="grade">
        <CharacterCard v-for="p in personagens" :key="p.id" :personagem="p" />
      </section>

      <nav>
        <button :disabled="pagina === 1" @click="mudarPagina(-1)">Anterior</button>
        <span>Página {{ pagina }} de {{ totalPaginas }}</span>
        <button :disabled="pagina === totalPaginas" @click="mudarPagina(1)">Próxima</button>
      </nav>
    </template>
  </main>
</template>

<script>
import CharacterCard from "./components/CharacterCard.vue";

export default {
  name: "App",
  components: { CharacterCard },
  data() {
    return { personagens: [], pagina: 1, totalPaginas: 1, carregando: false, erro: "" };
  },
  methods: {
    async buscar() {
      this.carregando = true;
      this.erro = "";
      try {
        const resposta = await fetch(
          `https://rickandmortyapi.com/api/character?page=${this.pagina}`
        );
        if (!resposta.ok) throw new Error();
        const dados = await resposta.json();
        this.personagens = dados.results;
        this.totalPaginas = dados.info.pages;
      } catch {
        this.erro = "Não foi possível carregar os personagens.";
      } finally {
        this.carregando = false;
      }
    },
    mudarPagina(passo) {
      this.pagina += passo;
      this.buscar();
    },
  },
  mounted() {
    this.buscar();
  },
};
</script>

<style>
body { margin: 0; background: #14202b; color: #f2f5f7; font-family: system-ui, sans-serif; }
main { max-width: 1100px; margin: 0 auto; padding: 24px; text-align: center; }
.grade { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 20px; }
nav { display: flex; justify-content: center; align-items: center; gap: 16px; margin-top: 24px; }
button { padding: 8px 16px; border: 0; border-radius: 6px; background: #97ce4c; color: #14202b; cursor: pointer; }
button:disabled { opacity: 0.4; cursor: default; }
</style>
