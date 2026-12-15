<template>
  <main>
    <h1>Deputados Federais</h1>
    <input v-model="busca" placeholder="Buscar por nome, partido ou UF" />
    <p v-if="isLoading">Carregando...</p>
    <p v-else-if="erro">{{ erro }}</p>
    <section v-else class="grade">
      <article v-for="d in filtrados" :key="d.id">
        <img :src="d.urlFoto" :alt="d.nome" loading="lazy" />
        <h2>{{ d.nome }}</h2>
        <p>{{ d.siglaPartido }} - {{ d.siglaUf }}</p>
      </article>
    </section>
  </main>
</template>

<script>
export default {
  name: "App",
  data() {
    return { deputados: [], busca: "", isLoading: true, erro: "" };
  },
  computed: {
    filtrados() {
      const termo = this.busca.toLowerCase();
      return this.deputados.filter((d) =>
        `${d.nome} ${d.siglaPartido} ${d.siglaUf}`.toLowerCase().includes(termo)
      );
    },
  },
  async mounted() {
    try {
      const resposta = await fetch(
        "https://dadosabertos.camara.leg.br/api/v2/deputados?ordem=ASC&ordenarPor=nome"
      );
      if (!resposta.ok) throw new Error();
      this.deputados = (await resposta.json()).dados;
    } catch {
      this.erro = "Não foi possível carregar os deputados.";
    } finally {
      this.isLoading = false;
    }
  },
};
</script>

<style>
body { font-family: system-ui, sans-serif; background: #f2f4f3; color: #1d2b22; }
main { max-width: 1100px; margin: auto; text-align: center; }
input { padding: 10px; width: min(400px, 90%); margin-bottom: 20px; }
.grade { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 16px; }
article { background: #fff; border-radius: 10px; padding: 12px; border-top: 4px solid #1f7a44; }
img { width: 100%; border-radius: 6px; }
h2 { font-size: 1rem; }
</style>
