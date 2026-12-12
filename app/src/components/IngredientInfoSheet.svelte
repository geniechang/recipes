<script>
  // Ingredient info bottom sheet (design 14): name + other-language name, categories, About, Storage, Also known as.
  // From a recipe page it also offers a link to the full ingredient page.
  import Sheet from './Sheet.svelte';
  import Icon from './Icon.svelte';
  import { app } from '../lib/store.svelte.js';
  import { strings, lt } from '../lib/i18n.js';
  import { ingredientUsage } from '../lib/model.js';
  import { go } from '../lib/router.svelte.js';
  let { ing, onclose, showLink = false } = $props();
  const lang = $derived(app.settings.lang);
  const t = $derived(strings(lang));
  const catNames = $derived((ing?.categories || []).map((c) => lt(app.data?.ingredientCategories?.find((x) => x.id === c)?.name, lang)).filter(Boolean).join(' · '));
  const count = $derived(showLink ? (ingredientUsage(app.data).get(ing?.id) || []).length : 0);
  function open() { const id = ing.id; go(`/ingredient/${id}`); onclose(); }
</script>

<Sheet title={lt(ing.name, lang)} titleNote={ing.name[lang === 'zh' ? 'en' : 'zh']} subtitle={catNames} {onclose}>
  {#if ing.about}<h3 class="label" class:zh={lang === 'zh'}>{t.about}</h3><p>{lt(ing.about, lang)}</p>{/if}
  {#if ing.storage}<h3 class="label" class:zh={lang === 'zh'}>{t.storage}</h3><p>{lt(ing.storage, lang)}</p>{/if}
  {#if ing.aliases?.zh?.length || ing.aliases?.en?.length}
    <h3 class="label" class:zh={lang === 'zh'}>{t.aliases}</h3>
    <dl class="aliases">
      {#if ing.aliases.zh?.length}<dt>中文</dt><dd lang="zh-Hant">{ing.aliases.zh.join('、')}</dd>{/if}
      {#if ing.aliases.en?.length}<dt>English</dt><dd lang="en">{ing.aliases.en.join(' · ')}</dd>{/if}
    </dl>
  {/if}
  {#if showLink}
    <button class="link" onclick={open}>
      <span class="txt"><span class="name">{t.viewIngredient}</span><span class="sub">{t.usedInN(count)}</span></span>
      <Icon name="chevron-right" size={18} stroke={2} />
    </button>
  {/if}
</Sheet>

<style>
  h3 { margin: var(--spacing-4) 0 var(--spacing-1-5); }
  p { margin: 0; font-size: var(--text-md); line-height: var(--leading-relaxed); }
  .aliases { margin: 0; display: flex; flex-direction: column; gap: var(--spacing-1-5); }
  .aliases dt { color: var(--color-text-muted); font-size: var(--text-xs); line-height: var(--leading-xs); }
  .aliases dd { margin: 0 0 var(--spacing-1); font-size: var(--text-md); line-height: var(--leading-relaxed); }
  .link {
    display: flex; align-items: center; gap: var(--spacing-3); width: 100%; min-height: 56px; margin-top: var(--spacing-6);
    padding: var(--spacing-3) var(--spacing-3) var(--spacing-3) var(--spacing-4); border-radius: var(--radius-lg);
    background: var(--color-surface); text-align: left; color: var(--color-text);
  }
  .link:active { background: var(--color-pressed); }
  .txt { flex: 1 1 0%; display: flex; flex-direction: column; }
  .name { font-size: var(--text-base); font-weight: var(--font-weight-semibold); line-height: var(--leading-md); }
  .sub { color: var(--color-text-muted); font-size: var(--text-sm); line-height: var(--leading-sm); }
</style>
