<template>
  <div>
    <h1 class="h3 mb-4">Cardápio</h1>
    <alerta-component :tipo="alerta.tipo" :mensagem="alerta.mensagem" />
    <div v-if="isLoading" class="text-center my-4">
      <div class="spinner-border text-warning" role="status"></div>
      <p>Carregando...</p>
    </div>
    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
      <div v-for="pizza in listaMenu" :key="pizza.id" class="col">
        <div class="card h-100">
          <img
            :src="pizza.foto"
            class="card-img-top"
            style="height: 180px; object-fit: cover"
          />
          <div class="card-body d-flex flex-column">
            <div class="d-flex justify-content-between mb-2">
              <h2 class="h5 mb-0">{{ pizza.nome }}</h2>
              <span v-if="pizza.limitado" class="badge bg-danger">Edição limitada</span>
              <span class="badge bg-success">R$ {{ pizza.valor }}</span>
            </div>
            <p class="card-text text-muted small flex-grow-1">
              {{ pizza.descricao }}
            </p>
            <button
              @click="selecionar(pizza)"
              class="btn btn-outline-warning fw-bold w-100 mt-2"
            >
              Monte a sua
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import AlertaComponent from "@/components/AlertaComponent.vue";

export default {
  components: { AlertaComponent },
  name: "MenuView",
  data() {
    return {
      listaMenu: [],
      isLoading: true,
      alerta: { tipo: "danger", mensagem: "" },
    };
  },
  methods: {
    async consultarMenu() {
      try {
        const response = await fetch(`${this.$apiUrl}/menu`);
        if (!response.ok) throw new Error();
        const { limitado, pizzas } = await response.json();
        this.listaMenu = [...limitado.map((p) => ({ ...p, limitado: true })), ...pizzas];
      } catch {
        this.alerta.mensagem = "Não foi possível carregar o cardápio.";
      } finally {
        this.isLoading = false;
      }
    },
    selecionar(pizzaSelecionada) {
      this.$router.push({
        path: "/config-pedido",
        query: {
          pizza: encodeURIComponent(JSON.stringify(pizzaSelecionada)),
        },
      });
    },
  },
  mounted() {
    this.consultarMenu();
  },
};
</script>

<style scoped></style>
