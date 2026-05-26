<script setup>
import { nextTick, ref } from 'vue'

const N8N_WEBHOOK_URL = import.meta.env.VITE_N8N_WEBHOOK_URL || ''
const N8N_JWT = import.meta.env.VITE_N8N_JWT || ''

const description = ref('')
const outputResult = ref('')
const isLoading = ref(false)
const error = ref('')
const textareaRef = ref(null)

let errorTimer = null

function showError(message) {
  error.value = message

  window.clearTimeout(errorTimer)
  errorTimer = window.setTimeout(() => {
    error.value = ''
  }, 4200)
}

async function focusTextarea() {
  await nextTick()
  textareaRef.value?.focus()
}

async function submitDescription() {
  const cleanDescription = description.value.trim()

  if (!cleanDescription || isLoading.value) {
    return
  }

  if (!N8N_WEBHOOK_URL || !N8N_JWT) {
    showError('Configuration manquante')
    return
  }

  isLoading.value = true
  error.value = ''
  outputResult.value

  try {
    const response = await fetch(N8N_WEBHOOK_URL, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'session': `${N8N_JWT}`,
      },
      body: JSON.stringify({
        description: cleanDescription,
      }),
    })

    if (!response.ok) {
      throw new Error(`Erreur HTTP ${response.status}`)
    }

    const data = await response.json()
    console.log(data)

    if (!data || typeof data.output !== 'string') {
      throw new Error('Réponse n8n invalide : le champ "output" est manquant.')
    }

    outputResult.value = data.output
    description.value = ''

    await focusTextarea()
  } catch (requestError) {
    showError(
      requestError instanceof Error
        ? requestError.message
        : 'Une erreur est survenue pendant la requête.',
    )
  } finally {
    isLoading.value = false
  }
}

function handleKeydown(event) {
  const isSubmitShortcut = (event.metaKey || event.ctrlKey) && event.key === 'Enter'

  if (isSubmitShortcut) {
    event.preventDefault()
    submitDescription()
  }
}
</script>

<template>
  <main class="n8n-interface">
    <section class="shell" aria-labelledby="interface-title">
      <div class="header">
        <p class="eyebrow">Qualification OPQIBI</p>

        <div class="title-row">
          <h1 id="interface-title">Analyse de description</h1>
          <span class="status-pill" :data-loading="isLoading">
            {{ isLoading ? 'Traitement' : 'Prêt' }}
          </span>
        </div>

        <p class="subtitle">
          Décrivez votre besoin, puis envoyez-le au workflow n8n pour obtenir une réponse structurée.
        </p>
      </div>

      <form class="composer" @submit.prevent="submitDescription">
        <label class="field-label" for="description">
          Description
        </label>

        <div class="input-card">
          <textarea id="description" ref="textareaRef" v-model="description" class="textarea" :disabled="isLoading"
            placeholder="Exemple : qualification OPQIBI pour une mission d’ingénierie, audit, AMO, étude thermique..."
            rows="8" @keydown="handleKeydown" />

          <div class="composer-footer">
            <p class="shortcut">
              <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Entrée</kbd>
            </p>

            <button class="submit-button" type="submit" :disabled="isLoading || !description.trim()">
              <span v-if="isLoading" class="spinner" aria-hidden="true" />
              <span>{{ isLoading ? 'Envoi...' : 'Envoyer' }}</span>
            </button>
          </div>
        </div>
      </form>

      <Transition name="soft-reveal">
        <p v-if="error" class="error-message" role="alert">
          {{ error }}
        </p>
      </Transition>

      <Transition name="result-reveal">
        <section v-if="outputResult" class="result-card" aria-live="polite" aria-label="Résultat du workflow n8n">
          <p class="result-label">Résultat</p>
          <p class="result-text">
            {{ outputResult }}
          </p>
        </section>
      </Transition>
    </section>
  </main>
</template>

<style scoped>
.n8n-interface {
  --bg: #09090b;
  --panel: rgba(24, 24, 27, 0.72);
  --panel-strong: rgba(39, 39, 42, 0.86);
  --border: rgba(255, 255, 255, 0.08);
  --border-strong: rgba(255, 255, 255, 0.14);
  --text: #f4f4f5;
  --muted: #a1a1aa;
  --muted-soft: #71717a;
  --danger: #fca5a5;
  --danger-bg: rgba(127, 29, 29, 0.24);
  --accent: #fafafa;
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);

  min-height: 100dvh;
  display: grid;
  place-items: center;
  padding: 48px 20px;
  color: var(--text);
  background:
    radial-gradient(circle at 50% -20%, rgba(82, 82, 91, 0.28), transparent 34rem),
    radial-gradient(circle at 100% 10%, rgba(63, 63, 70, 0.18), transparent 28rem),
    var(--bg);
  font-family:
    Inter,
    Geist,
    ui-sans-serif,
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
}

.shell {
  width: min(100%, 760px);
  padding: 28px;
  border: 1px solid var(--border);
  border-radius: 28px;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.035), transparent 34%),
    var(--panel);
  box-shadow:
    0 32px 90px rgba(0, 0, 0, 0.42),
    inset 0 1px 0 rgba(255, 255, 255, 0.04);
  backdrop-filter: blur(18px);
}

.header {
  margin-bottom: 28px;
}

.eyebrow {
  margin: 0 0 10px;
  color: var(--muted-soft);
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

h1 {
  margin: 0;
  color: var(--text);
  font-size: clamp(2rem, 5vw, 3.4rem);
  font-weight: 650;
  letter-spacing: -0.06em;
  line-height: 0.96;
}

.subtitle {
  max-width: 620px;
  margin: 16px 0 0;
  color: var(--muted);
  font-size: 1rem;
  line-height: 1.7;
}

.status-pill {
  flex: 0 0 auto;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  min-height: 32px;
  padding: 0 12px;
  border: 1px solid var(--border);
  border-radius: 999px;
  color: var(--muted);
  background: rgba(255, 255, 255, 0.035);
  font-size: 0.78rem;
  font-weight: 600;
  transition:
    border-color 180ms var(--ease-out),
    color 180ms var(--ease-out),
    background-color 180ms var(--ease-out);
}

.status-pill::before {
  content: "";
  width: 7px;
  height: 7px;
  border-radius: 999px;
  background: #a1a1aa;
  box-shadow: 0 0 18px rgba(161, 161, 170, 0.35);
}

.status-pill[data-loading="true"] {
  color: var(--text);
  border-color: rgba(250, 250, 250, 0.18);
  background: rgba(250, 250, 250, 0.07);
}

.status-pill[data-loading="true"]::before {
  background: #f4f4f5;
  animation: pulse 900ms var(--ease-out) infinite;
}

.composer {
  display: grid;
  gap: 10px;
}

.field-label {
  color: var(--muted);
  font-size: 0.9rem;
  font-weight: 600;
}

.input-card {
  overflow: hidden;
  border: 1px solid var(--border);
  border-radius: 22px;
  background: rgba(9, 9, 11, 0.54);
  transition:
    border-color 200ms var(--ease-out),
    box-shadow 200ms var(--ease-out),
    background-color 200ms var(--ease-out);
}

.input-card:focus-within {
  border-color: var(--border-strong);
  background: rgba(9, 9, 11, 0.68);
  box-shadow:
    0 0 0 4px rgba(255, 255, 255, 0.035),
    0 18px 44px rgba(0, 0, 0, 0.28);
}

.textarea {
  width: 100%;
  min-height: 210px;
  padding: 20px 20px 14px;
  resize: vertical;
  border: 0;
  outline: 0;
  color: var(--text);
  background: transparent;
  font: inherit;
  font-size: 1rem;
  line-height: 1.7;
  caret-color: var(--accent);
}

.textarea::placeholder {
  color: rgba(161, 161, 170, 0.56);
}

.textarea:disabled {
  cursor: not-allowed;
  opacity: 0.62;
}

.composer-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 12px;
  border-top: 1px solid var(--border);
  background: rgba(255, 255, 255, 0.025);
}

.shortcut {
  margin: 0;
  color: var(--muted-soft);
  font-size: 0.82rem;
}

kbd {
  display: inline-flex;
  align-items: center;
  min-height: 22px;
  padding: 0 7px;
  border: 1px solid var(--border);
  border-bottom-color: rgba(255, 255, 255, 0.16);
  border-radius: 7px;
  color: var(--muted);
  background: rgba(255, 255, 255, 0.04);
  font: inherit;
  font-size: 0.75rem;
}

.submit-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  min-height: 42px;
  padding: 0 16px;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 14px;
  color: #09090b;
  background: #f4f4f5;
  font: inherit;
  font-size: 0.94rem;
  font-weight: 650;
  cursor: pointer;
  box-shadow:
    0 10px 24px rgba(255, 255, 255, 0.05),
    inset 0 1px 0 rgba(255, 255, 255, 0.44);
  transition:
    transform 160ms var(--ease-out),
    opacity 160ms var(--ease-out),
    background-color 200ms var(--ease-out),
    box-shadow 200ms var(--ease-out);
}

.submit-button:active:not(:disabled) {
  transform: scale(0.97);
}

.submit-button:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}

.submit-button:focus-visible {
  outline: 0;
  box-shadow:
    0 0 0 4px rgba(244, 244, 245, 0.12),
    inset 0 1px 0 rgba(255, 255, 255, 0.44);
}

.spinner {
  width: 15px;
  height: 15px;
  border: 2px solid rgba(9, 9, 11, 0.2);
  border-top-color: rgba(9, 9, 11, 0.82);
  border-radius: 999px;
  animation: spin 650ms linear infinite;
}

.error-message {
  margin: 14px 0 0;
  padding: 12px 14px;
  border: 1px solid rgba(252, 165, 165, 0.18);
  border-radius: 16px;
  color: var(--danger);
  background: var(--danger-bg);
  font-size: 0.92rem;
  line-height: 1.5;
}

.result-card {
  margin-top: 18px;
  padding: 18px;
  border: 1px solid var(--border);
  border-radius: 22px;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.035), transparent),
    var(--panel-strong);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.035);
}

.result-label {
  margin: 0 0 10px;
  color: var(--muted-soft);
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.result-text {
  margin: 0;
  color: var(--text);
  font-size: 1.02rem;
  font-weight: 700;
  line-height: 1.75;
  white-space: pre-wrap;
}

.soft-reveal-enter-active,
.soft-reveal-leave-active,
.result-reveal-enter-active,
.result-reveal-leave-active {
  transition:
    opacity 200ms var(--ease-out),
    transform 200ms var(--ease-out);
}

.soft-reveal-enter-from,
.soft-reveal-leave-to,
.result-reveal-enter-from,
.result-reveal-leave-to {
  opacity: 0;
  transform: translateY(8px) scale(0.98);
}

@media (hover: hover) and (pointer: fine) {
  .submit-button:hover:not(:disabled) {
    background: #ffffff;
    box-shadow:
      0 14px 32px rgba(255, 255, 255, 0.07),
      inset 0 1px 0 rgba(255, 255, 255, 0.5);
  }
}

@media (max-width: 620px) {
  .shell {
    padding: 20px;
    border-radius: 24px;
  }

  .title-row {
    align-items: flex-start;
    flex-direction: column;
  }

  .composer-footer {
    align-items: stretch;
    flex-direction: column;
  }

  .submit-button {
    width: 100%;
  }
}

@media (prefers-reduced-motion: reduce) {

  .status-pill::before,
  .spinner {
    animation: none;
  }

  .submit-button,
  .input-card,
  .soft-reveal-enter-active,
  .soft-reveal-leave-active,
  .result-reveal-enter-active,
  .result-reveal-leave-active {
    transition-duration: 1ms;
  }

  .soft-reveal-enter-from,
  .soft-reveal-leave-to,
  .result-reveal-enter-from,
  .result-reveal-leave-to {
    transform: none;
  }
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@keyframes pulse {
  50% {
    opacity: 0.45;
    transform: scale(0.86);
  }
}
</style>