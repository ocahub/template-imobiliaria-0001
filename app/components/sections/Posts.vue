<script setup lang="ts">
// Últimas do blog (Gestor de mídias › Blog). Sem post no ar, a seção não aparece no site.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
const blog = useRhBlogInfo()
// Site sem blog: nem consulta.
const data = blog.enabled ? (await useRhBlogPosts()).data : null
const posts = computed(() => (data?.value?.items ?? []).slice(0, Number(p.value.count) || 3))
</script>

<template>
  <section v-if="posts.length || editing" class="t-sec">
    <div class="t-wrap">
      <div class="t-head">
        <div>
          <RhText tag="h2" class="t-h2" path="title" :value="p.title" ph="Título" />
          <RhText tag="p" class="t-sub" path="subtitle" :value="p.subtitle" ph="Subtítulo" ml />
        </div>
        <NuxtLink v-if="blog.enabled" class="t-more" :to="blog.path"><RhText path="button" :value="p.button" ph="Ver todos os posts" /></NuxtLink>
      </div>
      <div v-if="posts.length" class="t-posts">
        <NuxtLink v-for="x in posts" :key="x.slug" :to="`${blog.path}/${x.slug}`" class="t-post">
          <RhImage v-if="x.cover" :image="x.cover.landscape" format="LANDSCAPE" class="t-post__img" sizes="(min-width: 1000px) 400px, 100vw" />
          <small>{{ rhBlogDate(x.publishedAt) }}</small>
          <h3>{{ x.title }}</h3>
          <p v-if="x.excerpt">{{ x.excerpt }}</p>
        </NuxtLink>
      </div>
      <p v-else class="t-sub">Os posts publicados em Gestor de mídias › Blog aparecem aqui.</p>
    </div>
  </section>
</template>
