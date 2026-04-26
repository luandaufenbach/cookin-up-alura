<template>
    <main class="conteudo-principal">
        <SuaLista :ingredientes="ingredientes" />
        <KeepAlive include="SelecionarIngredientes">
            <component :is="conteudo === 'SelecionarIngredientes' ? SelecionarIngredientes : MostrarReceitas"
                v-bind="conteudo === 'MostrarReceitas' ? { ingredientes } : {}"
                @adicionar-ingrediente="adicionarIngrediente($event as string)"
                @remover-ingrediente="removerIngrediente($event as string)"
                @buscar-receitas="navegar('MostrarReceitas')" @editar-receitas="navegar('SelecionarIngredientes')" />
        </KeepAlive>
    </main>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import SelecionarIngredientes from './SelecionarIngredientes.vue';
import SuaLista from './SuaLista.vue';
import MostrarReceitas from './MostrarReceitas.vue';

type Pagina = 'SelecionarIngredientes' | 'MostrarReceitas';

const ingredientes = ref<string[]>([])
const conteudo = ref<Pagina>('SelecionarIngredientes')

function adicionarIngrediente(ingrediente: string) {
    ingredientes.value.push(ingrediente);
    conteudo.value = 'SelecionarIngredientes'
}

function removerIngrediente(ingrediente: string) {
    ingredientes.value = ingredientes.value.filter(iLista => ingrediente !== iLista);
}

function navegar(pagina: Pagina) {
    conteudo.value = pagina;
}

</script>

<style scoped>
.conteudo-principal {
    padding: 6.5rem 7.5rem;
    border-radius: 3.75rem 3.75rem 0rem 0rem;
    background: var(--creme, #FFFAF3);
    color: var(--cinza, #444);

    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5rem;
}

@media only screen and (max-width: 1300px) {
    .conteudo-principal {
        padding: 5rem 3.75rem;
        gap: 3.5rem;
    }
}

@media only screen and (max-width: 767px) {
    .conteudo-principal {
        padding: 4rem 1.5rem;
        gap: 4rem;
    }
}
</style>
