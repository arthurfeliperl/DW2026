<template>
  <div class="mx-auto" style="max-width: 700px">
    <div class="card">
      <img
        :src="pizza ? pizza.foto : '/img/banner.svg'"
        class="card-img-top"
        style="height: 200px; object-fit: cover"
      />
      <div class="card-body">
        <h2 class="card-title h4">
          {{ pizza ? pizza.nome : "---" }}
        </h2>
        <alerta-component :tipo="alerta.tipo" :mensagem="alerta.mensagem" />
        <p class="small text-muted">* Campos obrigatórios</p>
        <form @submit.prevent="criarPedido">
          <div class="mb-3">
            <label class="form-label fw-bold">Nome Cliente *</label>
            <input
              v-model.trim="nomeCliente"
              required
              type="text"
              class="form-control"
              placeholder="Seu Nome"
            />
          </div>
          <div class="mb-3">
            <label class="form-label fw-bold">Tipo de Borda *</label>
            <select v-model="bordaSelecionada" required class="form-select">
              <option value="" selected>Selecione</option>
              <option
                v-for="borda in listaBordas"
                :key="borda.id"
                :value="borda"
              >
                {{ borda.descricao }}
              </option>
            </select>
          </div>
          <div class="mb-3">
            <label class="form-label fw-bold">Opcionais</label>
            <div class="border rounded p-2">
              <div
                v-for="opcional in listaComplementos"
                :key="opcional.id"
                class="form-check"
              >
                <input
                  :id="opcional.id"
                  :value="opcional"
                  v-model="listaComplementosSelecionados"
                  type="checkbox"
                  class="form-check-input"
                  placeholder="Seu Nome"
                />
                <label class="form-check-label">{{ opcional.nome }}</label>
              </div>
            </div>
          </div>
          <div class="mb-3">
            <label class="form-label fw-bold">Bebidas</label>
            <div class="border rounded p-2">
              <div
                v-for="bebida in listaBebidas"
                :key="bebida.id"
                class="form-check"
              >
                <input
                  :id="bebida.id"
                  :value="bebida"
                  v-model="listaBebidasSelecionadas"
                  type="checkbox"
                  class="form-check-input"
                  placeholder="Seu Nome"
                />
                <label class="form-check-label">{{ bebida.nome }}</label>
              </div>
            </div>
          </div>
          <button type="submit" class="btn btn-warning fw-bold w-100" :disabled="isLoading">
            {{ isLoading ? "Enviando..." : "Confirmar" }}
          </button>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import AlertaComponent from "@/components/AlertaComponent.vue";

export default {
  components: { AlertaComponent },
  name: "PedidoComponent",
  props: {
    pizza: { type: Object, default: null },
  },
  data() {
    return {
      listaBordas: [],
      listaComplementos: [],
      listaBebidas: [],
      bordaSelecionada: "",
      nomeCliente: "",
      listaComplementosSelecionados: [],
      listaBebidasSelecionadas: [],
      isLoading: false,
      alerta: { tipo: "success", mensagem: "" },
    };
  },
  methods: {
    async getTiposBordas() {
      const response = await fetch(`${this.$apiUrl}/tipos_bordas`);
      this.listaBordas = await response.json();
    },
    async getOpcionais() {
      const response = await fetch(`${this.$apiUrl}/opcionais`);
      const opcionais = await response.json();
      this.listaBebidas = opcionais.bebidas;
      this.listaComplementos = opcionais.complemento;
    },
    async criarPedido() {
      if (!this.pizza || !this.nomeCliente || !this.bordaSelecionada) {
        this.alerta = { tipo: "warning", mensagem: "Escolha a pizza e preencha os campos obrigatórios." };
        return;
      }
      this.isLoading = true;
      try {
        const response = await fetch(`${this.$apiUrl}/pedidos`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            nome: this.nomeCliente,
            borda: this.bordaSelecionada,
            bebidas: this.listaBebidasSelecionadas,
            complemento: this.listaComplementosSelecionados,
            pizza: this.pizza,
            statusId: 5,
          }),
        });
        if (!response.ok) throw new Error();
        this.alerta = { tipo: "success", mensagem: "Pedido realizado com sucesso!" };
        setTimeout(() => this.$router.push("/pedidos"), 1500);
      } catch {
        this.alerta = { tipo: "danger", mensagem: "Não foi possível fazer o pedido." };
        this.isLoading = false;
      }
    },
  },
  mounted() {
    this.getTiposBordas();
    this.getOpcionais();
  },
};
</script>
