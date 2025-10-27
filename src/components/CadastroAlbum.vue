
<script setup>
import { reactive, ref } from 'vue'

defineProps({
  nomeArtista: {
    type: String,
    default: "artista favorito"
  }
})

const novoAlbum = reactive({
  titulo: '',
  anoLancamento: ''
})

const cadastroConcluido = ref(false)

function cadastrar() {  
  cadastroConcluido.value = true
}
</script>


  
<template>
  <div class="cadastro-simples">
    <h2>Registrar novo album de {{ nomeArtista }}</h2>

    <!-- 5. Renderização Condicional (v-if / v-else) -->
    <div v-if="cadastroConcluido" class="sucesso">
      <p>✅ Cadastro de **{{novoAlbum.titulo }}** realizado com sucesso!</p>
      <p>ano laçamento: **{{ novoAlbum.anoLancamento }}**</p>
      <button @click="cadastroConcluido = false">Novo Cadastro</button>
    </div>

    <form v-else @submit.prevent="cadastrar">
      <div class="form-group">
        <label for="nome">titulo:</label>
        <!-- Diretiva v-model: Cria uma ligação bidirecional entre o input e o estado 'usuario.nome' -->
        <input type="text" id="titulo" v-model="novoAlbum.titulo" required>
      </div>

      <div class="form-group">
        <label for="anoLançamento">ano de lançamento:</label>
        <input type="number" id="anoLançamento" v-model="novoAlbum.anoLancamento" required>
      </div>

      <button type="submit" :disabled="!novoAlbum.anoLancamento || !novoAlbum.anoLancamento">
        Cadastrar
      </button>
    </form>
  </div>

</template>

<style scoped>
.cadastro-simples {
  margin-top: 2rem;
  padding: 1rem;
  border: 1px solid #ccc;
  border-radius: 8px;
}
.form-group {
  margin-bottom: 1rem;
}
.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
}
.form-group input {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.sucesso {
  padding: 1rem;
  background-color: #e6ffe6;
  border: 1px solid #42b883;
  border-radius: 4px;
}
.sucesso p {
    margin-bottom: 1rem;
}
</style>