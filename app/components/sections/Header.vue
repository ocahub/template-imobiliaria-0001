<script setup lang="ts">
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const store = useRhStore()
const { menu } = useRhSite()
const company = useRhCompany()
const logo = computed(() => p.value.logoImage || store.value?.logoUrl || '')
const name = computed(() => company.text(p.value.logo) || store.value?.name || '')
const open = ref(false)
// Blog (00049): no menu quando o site tem post no ar e a opção do cabeçalho não está em Esconder.
const blog = useRhBlogInfo()
const showBlog = computed(() => blog.enabled && p.value.blogMenu !== 'nao')
</script>

<template>
  <header class="t-header">
    <div class="t-wrap t-header__row">
      <NuxtLink to="/" class="t-logo" :aria-label="name">
        <img v-if="logo" class="t-logo__img" :src="logo" :alt="name">
        <template v-else><span class="t-logo__mark" /><RhText path="logo" :value="p.logo" ph="Nome da marca" /></template>
      </NuxtLink>
      <nav class="t-nav" :class="{ 't-nav--open': open }" aria-label="Menu">
        <NuxtLink to="/imoveis?operacao=VENDA" @click="open = false">Comprar</NuxtLink>
        <NuxtLink to="/imoveis?operacao=LOCACAO" @click="open = false">Alugar</NuxtLink>
        <NuxtLink v-for="m in menu" :key="m.id" :to="m.slug" @click="open = false">{{ m.title }}</NuxtLink>
        <NuxtLink v-if="showBlog" :to="blog.path" @click="open = false">{{ p.blogLabel || 'Blog' }}</NuxtLink>
      </nav>
      <div class="t-header__cta">
        <RhText class="t-phone" path="phone" :value="p.phone" ph="Telefone" />
        <RhWhatsappButton class="t-btn t-btn--accent" source="cabecalho"><RhText path="cta" :value="p.cta" ph="Botão" /></RhWhatsappButton>
      </div>
      <button type="button" class="t-burger" :aria-expanded="open" aria-label="Abrir menu" @click="open = !open"><i /><i /><i /></button>
    </div>
  </header>
</template>
