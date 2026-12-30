<template>
  <div ref="rootRef">
    <div class="container mx-auto px-4 lg:flex lg:items-start lg:gap-6">
      <aside class="catalog-aside min-w-0 lg:sticky lg:top-20 lg:w-56 lg:shrink-0 lg:overflow-y-auto lg:rounded-2xl lg:bg-card lg:p-3">
        <div class="relative">
          <Search class="pointer-events-none absolute left-3.5 top-1/2 h-5 w-5 -translate-y-1/2 text-muted-foreground" aria-hidden="true" />
          <input
            v-model="searchQuery"
            type="search"
            class="catalog-search h-11 w-full rounded-xl border bg-card pl-11 pr-11 text-base text-foreground placeholder:text-muted-foreground focus:border-primary focus:outline-none focus:ring-2 focus:ring-primary/20 lg:bg-secondary lg:text-sm"
            :placeholder="t('products.searchPlaceholder')"
            :aria-label="t('products.searchPlaceholder')"
            @keydown.enter="onSearch"
          />
          <button
            v-if="searchQuery"
            type="button"
            class="absolute inset-y-0 right-0 grid w-11 place-items-center text-muted-foreground hover:text-foreground"
            :aria-label="t('blog.searchClear')"
            @click="clearSearch"
          >
            <X class="h-4 w-4" />
          </button>
        </div>

        <nav :aria-label="t('products.categoryLabel')" class="mt-3">
          <h2 class="mb-2 hidden px-3 text-xs font-semibold text-muted-foreground lg:block">{{ t('products.categoryLabel') }}</h2>
          <div ref="railRef" class="catalog-rail flex gap-2 lg:flex-col lg:gap-1">
            <button type="button" :class="railClass(selectedCategory === null)" :aria-pressed="selectedCategory === null" @click="selectCategory(null)">
              <LayoutGrid class="h-4 w-4 shrink-0" aria-hidden="true" />
              {{ t('products.allCategories') }}
            </button>
            <template v-for="group in categoryGroups" :key="group.id">
              <button type="button" :class="railClass(activeGroup?.id === group.id)" :aria-pressed="activeGroup?.id === group.id" @click="selectCategory(group.id)">
                <img v-if="group.icon" :src="getImageUrl(group.icon)" alt="" loading="lazy" class="h-5 w-5 shrink-0 rounded-md object-cover" />
                <span v-else-if="hasCategoryIcons" class="hidden h-5 w-5 shrink-0 lg:block"></span>
                <span class="truncate">{{ getLocalizedText(group.name) }}</span>
                <ChevronRight v-if="group.children.length" class="ml-auto hidden h-4 w-4 shrink-0 lg:block" :class="activeGroup?.id === group.id && 'rotate-90'" aria-hidden="true" />
              </button>
              <div v-if="activeGroup?.id === group.id && group.children.length" class="my-1 ml-5 hidden flex-col gap-1 border-l pl-2 lg:flex">
                <button
                  v-for="child in group.children"
                  :key="child.id"
                  type="button"
                  class="min-h-9 rounded-lg px-2.5 text-left text-sm focus-visible:outline-2 focus-visible:outline-primary"
                  :class="selectedCategory === child.id ? 'bg-secondary font-semibold text-foreground' : 'text-muted-foreground hover:text-foreground'"
                  :aria-pressed="selectedCategory === child.id"
                  @click="selectCategory(child.id)"
                >
                  {{ getLocalizedText(child.name) }}
                </button>
              </div>
            </template>
          </div>
          <div v-if="activeGroup?.children.length" class="catalog-rail mt-2 flex gap-2 lg:hidden">
            <button
              v-for="child in activeGroup.children"
              :key="child.id"
              type="button"
              :class="railClass(selectedCategory === child.id)"
              :aria-pressed="selectedCategory === child.id"
              @click="selectCategory(child.id)"
            >
              {{ getLocalizedText(child.name) }}
            </button>
          </div>
        </nav>
      </aside>

      <div class="min-w-0 flex-1 pt-4 lg:pt-0">
        <div class="mb-3 flex flex-wrap items-center justify-between gap-2">
          <div class="flex min-w-0 flex-1 items-baseline gap-2">
            <h2 class="truncate text-xl font-bold tracking-tight md:text-2xl">
              {{ selectedName || t('products.allCategories') }}
            </h2>
            <span v-if="!loading" role="status" class="shrink-0 text-xs tabular-nums text-muted-foreground sm:text-sm">
              {{ t('products.matchCount', { count: total }) }}
            </span>
          </div>
          <div class="flex shrink-0 items-center gap-1 rounded-xl bg-card p-1">
            <button
              type="button"
              class="view-button"
              :aria-pressed="!isList"
              :aria-label="t('products.gridView')"
              :title="t('products.gridView')"
              @click="view = 'grid'"
            >
              <LayoutGrid class="h-[18px] w-[18px]" aria-hidden="true" />
            </button>
            <button
              type="button"
              class="view-button"
              :aria-pressed="isList"
              :aria-label="t('products.listView')"
              :title="t('products.listView')"
              @click="view = 'list'"
            >
              <List class="h-5 w-5" aria-hidden="true" />
            </button>
          </div>
        </div>
        <div v-if="searchQuery || selectedCategory" class="mb-3 flex items-center justify-between gap-2 text-sm">
          <span v-if="searchQuery" class="truncate text-muted-foreground">{{ searchQuery }}</span>
          <button type="button" class="ml-auto flex min-h-9 shrink-0 items-center gap-1 font-medium hover:underline" @click="resetFilters">
            <X class="h-4 w-4" aria-hidden="true" />
            {{ t('products.clearFilters') }}
          </button>
        </div>
        <div v-if="loading" :class="isList ? 'theme-float rounded-[22px] bg-card p-2 md:p-3' : gridClass" aria-hidden="true">
          <template v-if="isList">
            <div v-for="i in 8" :key="i" class="flex items-center gap-3 px-2 py-2 md:px-3">
              <div class="h-12 w-12 shrink-0 rounded-xl theme-skeleton"></div>
              <div class="h-4 w-1/3 rounded theme-skeleton"></div>
              <div class="ml-auto h-5 w-20 rounded theme-skeleton"></div>
            </div>
          </template>
          <div v-for="i in 12" v-else :key="i" class="theme-float rounded-2xl bg-card p-1.5">
            <div class="aspect-[2/1] rounded-xl theme-skeleton"></div>
            <div class="space-y-2 px-2.5 pb-2 pt-3">
              <div class="h-4 w-full rounded theme-skeleton"></div>
              <div class="h-3 w-16 rounded theme-skeleton"></div>
              <div class="flex items-end justify-between pt-3">
                <div class="h-6 w-20 rounded theme-skeleton"></div>
                <div class="h-10 w-10 rounded-full theme-skeleton"></div>
              </div>
            </div>
          </div>
        </div>

        <template v-else-if="groups.length > 0">
          <!-- 列表模式：每个分类是一张价目表，表头一行、商品一行一条 -->
          <template v-if="isList">
            <section v-for="group in groups" :key="group.categoryId ?? 'uncategorized'" class="theme-float mb-5 rounded-[22px] bg-card p-2 last:mb-0 md:p-3">
              <div v-if="!selectedCategory" class="flex items-center gap-3 px-2 pb-2 pt-1.5 md:px-3 md:pt-2">
                <img v-if="group.categoryIcon" :src="getImageUrl(group.categoryIcon)" alt="" loading="lazy" class="h-8 w-8 shrink-0 rounded-[10px] object-cover" />
                <h3 class="min-w-0 truncate text-[17px] font-bold tracking-tight md:text-[19px]">{{ group.categoryName }}</h3>
                <span class="shrink-0 rounded-full bg-secondary px-2 text-xs font-semibold leading-[22px] tabular-nums text-muted-foreground">{{ group.products.length }}</span>
                <button
                  v-if="group.categoryId"
                  type="button"
                  class="theme-pill-link ml-auto shrink-0 min-h-9"
                  @click="selectCategory(group.categoryId)"
                >
                  {{ t('home.featured.viewAll') }}
                  <ChevronRight class="h-3.5 w-3.5" aria-hidden="true" />
                </button>
              </div>
              <div class="hidden items-center gap-x-4 px-3 pb-2 text-xs text-muted-foreground" :class="rowColsClass" aria-hidden="true">
                <span>{{ t('bottomNav.products') }}</span>
                <span>{{ t('productDetail.fulfillmentLabel') }}</span>
                <span>{{ t('quickBuy.stock') }}</span>
                <span class="text-right">{{ t('products.price') }}</span>
                <span></span>
              </div>
              <div class="flex flex-col gap-1.5">
                <ProductCard
                  v-for="product in group.products"
                  :key="product.id"
                  :product="product"
                  row
                  @click="goToProduct"
                  @quick-buy="openQuickBuy"
                />
              </div>
            </section>
          </template>

          <template v-else>
          <section v-for="group in groups" :key="group.categoryId ?? 'uncategorized'" class="mb-9 last:mb-0">
            <div v-if="!selectedCategory" class="mb-2 flex items-center gap-3">
              <img v-if="group.categoryIcon" :src="getImageUrl(group.categoryIcon)" alt="" loading="lazy" class="h-9 w-9 shrink-0 rounded-[11px] object-cover" />
              <h3 class="min-w-0 truncate text-[17px] font-semibold tracking-tight md:text-[19px]">{{ group.categoryName }}</h3>
              <!-- 分页下一页里未必装得下整个分类，可点进去看全部 -->
              <button
                v-if="group.categoryId"
                type="button"
                class="theme-pill-link ml-auto shrink-0 min-h-9"
                @click="selectCategory(group.categoryId)"
              >
                {{ t('home.featured.viewAll') }}
                <ChevronRight class="h-3.5 w-3.5" aria-hidden="true" />
              </button>
            </div>
            <div :class="gridClass">
              <ProductCard
                v-for="product in group.products"
                :key="product.id"
                :product="product"
                @click="goToProduct"
                @quick-buy="openQuickBuy"
              />
            </div>
          </section>
          </template>

          <PaginationNav
            :current-page="currentPage"
            :total-pages="totalPages"
            :loading="loading"
            compact
            :scroll-top="false"
            @change-page="changePage"
          />
        </template>

        <EmptyState
          v-else
          size="lg"
          :icon="(searchQuery || selectedCategory) ? 'search' : 'package'"
          :title="(searchQuery || selectedCategory) ? t('products.emptyFiltered') : t('products.empty')"
        />
      </div>
    </div>

    <ProductQuickBuy
      v-if="quickBuyProduct"
      :product="quickBuyProduct"
      :visible="quickBuyVisible"
      @update:visible="quickBuyVisible = $event"
    />
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { useSessionStorage } from '@vueuse/core'
import { useI18n } from 'vue-i18n'
import { ChevronRight, LayoutGrid, List, Search, X } from 'lucide-vue-next'
import { getImageUrl } from '../utils/image'
import { useLocalized } from '../composables/useProduct'
import { useProductList } from '../composables/useProductList'
import { useProductListGroups } from '../composables/useProductListGroups'
import ProductCard, { rowColsClass } from './ProductCard.vue'
import ProductQuickBuy from './ProductQuickBuy.vue'
import PaginationNav from './PaginationNav.vue'
import EmptyState from './EmptyState.vue'

const props = withDefaults(defineProps<{
  /** 取消分类筛选后回到的路由 */
  homeRouteName?: string
  /** grid：卡片网格；list：紧凑的横条，一屏能看更多商品 */
  layout?: 'grid' | 'list'
}>(), {
  homeRouteName: 'home',
  layout: 'grid',
})

const emit = defineEmits<{
  /** 当前选中分类的本地化名称（未选为空串），供页面设置 SEO 标题 */
  categoryName: [name: string]
}>()

const router = useRouter()
const { t } = useI18n()
const rootRef = ref<HTMLElement | null>(null)
const { getLocalizedText } = useLocalized()

const {
  loading,
  products,
  selectedCategory,
  searchQuery,
  currentPage,
  totalPages,
  total,
  categoryGroups,
  categoryMap,
  selectCategory,
  changePage,
  clearSearch,
  onSearch,
  initialize,
  cleanup,
} = useProductList({
  pageSize: 24,
  homeRouteName: props.homeRouteName,
  // 首页商品区上面还有横幅，翻页后回到商品区顶部（留出固定导航栏的高度），而不是整页顶部
  getScrollTop: () => Math.max(0, (rootRef.value?.getBoundingClientRect().top ?? 0) + window.scrollY - 96),
})

const groups = useProductListGroups(products, categoryMap)

// 大屏左侧有分类栏，网格比通栏时少一列
const view = useSessionStorage('dj-classic-catalog-view', '')
const isList = computed(() => (view.value || props.layout) === 'list')
const gridClass = 'grid grid-cols-2 gap-3 sm:grid-cols-3 md:gap-4 xl:grid-cols-4 2xl:grid-cols-5'
// 只要有一个分类带图标，左侧栏就给所有项留出图标位，文字才能对齐
const hasCategoryIcons = computed(() => categoryGroups.value.some((group) => group.icon))

// 选中的是子分类时，高亮它所属的一级分类
const activeGroup = computed(() => {
  const id = selectedCategory.value
  if (!id) return undefined
  return categoryGroups.value.find((group) => group.id === id || group.children.some((child) => child.id === id))
})

const railClass = (active: boolean) => [
  'flex h-10 max-w-[85%] shrink-0 items-center gap-2 rounded-xl px-3 text-left text-sm font-medium transition-colors lg:w-full lg:max-w-none focus-visible:outline-2 focus-visible:outline-primary',
  active ? 'bg-foreground text-background' : 'bg-card text-muted-foreground hover:bg-secondary hover:text-foreground',
]

const selectedName = computed(() => {
  const category = selectedCategory.value ? categoryMap.value.get(selectedCategory.value) : undefined
  return category ? getLocalizedText(category.name) : ''
})
watch(selectedName, (name) => emit('categoryName', name))

const railRef = ref<HTMLElement | null>(null)
watch([activeGroup, categoryGroups], () => {
  const rail = railRef.value
  const active = rail?.querySelector<HTMLElement>('[aria-pressed="true"]')
  if (rail && active && rail.scrollWidth > rail.clientWidth) {
    rail.scrollLeft = active.offsetLeft - (rail.clientWidth - active.offsetWidth) / 2
  }
}, { flush: 'post' })

const resetFilters = () => {
  clearSearch()
  selectCategory(null)
}

const quickBuyProduct = ref<any>(null)
const quickBuyVisible = ref(false)
const openQuickBuy = (product: any) => {
  quickBuyProduct.value = product
  quickBuyVisible.value = true
}

const goToProduct = (slug: string) => {
  router.push(`/products/${slug}`)
}

onMounted(initialize)
onUnmounted(cleanup)
</script>

<style scoped>
@reference "../style.css";
.view-button {
  @apply grid h-9 w-9 place-items-center rounded-lg text-muted-foreground transition-colors hover:bg-secondary focus-visible:outline-2 focus-visible:outline-primary;
}
.view-button[aria-pressed="true"] {
  @apply bg-foreground text-background;
}

/* 分类栏只在大屏是一块浮起的面板；高度不超过视口，分类多时内部滚动 */
@media (min-width: 1024px) {
  .catalog-aside {
    max-height: calc(100vh - 6.5rem);
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04), 0 10px 28px -14px rgba(0, 0, 0, 0.14);
  }
  .dark .catalog-aside {
    box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.06);
  }
}

@media (max-width: 1023.98px) {
  .catalog-rail {
    position: relative;
    overflow-x: auto;
    scrollbar-width: none;
    padding-block: 2px;
  }
}

/* 已有自绘的清除按钮 */
.catalog-search::-webkit-search-cancel-button {
  display: none;
}
</style>
