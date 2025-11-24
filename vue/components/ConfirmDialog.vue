<template>
  <transition name="fade">
    <div
      v-if="proxyOpen"
      class="modal-backdrop"
      tabindex="-1"
      ref="backdrop"
      role="presentation"
      @click.self="onBackdrop"
      @keydown.esc.prevent="onEsc"
    >
      <div
        class="modal-card small"
        role="dialog"
        aria-modal="true"
        :aria-label="title || 'Confirm dialog'"
      >
        <div class="modal-title">
          <span v-if="title">{{ title }}</span>
        </div>

        <div class="modal-body">
          <p v-if="message" class="msg" v-html="message"></p>
          <slot />
        </div>

        <div class="modal-actions">
          <button
            type="button"
            class="btn"
            :class="danger ? 'btn-danger' : 'btn-primary'"
            @click="$emit('confirm')"
          >
            {{ confirmText }}
          </button>
          <button type="button" class="btn btn-primary" @click="close">
            {{ cancelText }}
          </button>
        </div>
      </div>
    </div>
  </transition>
</template>

<script>
export default {
  name: 'ConfirmDialog',
  props: {
    open: { type: Boolean, default: false },
    title: { type: String, default: 'Confirm' },
    message: { type: String, default: '' },
    confirmText: { type: String, default: 'OK' },
    cancelText: { type: String, default: 'Cancel' },
    danger: { type: Boolean, default: false },
    closeOnBackdrop: { type: Boolean, default: true }
  },
  computed: {
    proxyOpen: {
      get () { return this.open },
      set (v) { this.$emit('update:open', v) }
    }
  },
  watch: {
    proxyOpen (v) { v ? this.onOpen() : this.onClose() }
  },
  mounted () { if (this.proxyOpen) this.onOpen() },
  methods: {
    onOpen () {
      this._prevActive = document.activeElement
      this.$nextTick(() => {
        const el = this.$refs.backdrop
        el.focus()
      })
      document.body.style.overflow = 'hidden'
    },
    onClose () {
      document.body.style.overflow = ''
      this._prevActive.focus()
    },
    close () {
      this.$emit('update:open', false)
      this.$emit('cancel')
      this.$emit('close')
    },
    onBackdrop () {
      if (!this.closeOnBackdrop) return
      this.close()
    },
    onEsc () {
      this.close()
    }
  }
}
</script>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity .12s linear }
.fade-enter, .fade-leave-to { opacity: 0 }

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.35);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 99999;
  outline: none;
  pointer-events: auto;
}
.modal-card {
  width: 540px;
  max-width: 92vw;
  background: #fff;
  border-radius: 6px;
  padding: 18px 18px 16px;
  box-shadow: 0 10px 28px rgba(0,0,0,0.25);
  z-index: 100000;
}
.modal-card.small { width: 420px }

.modal-title { margin-bottom: 10px; position: relative }
.modal-title span { color: #000; font-weight: 700 }
.btn-close {
  position: absolute; right: 6px; top: -2px;
  background: transparent; border: none; font-size: 20px; cursor: pointer
}

.modal-body { margin-top: 6px }
.msg { margin: 0 0 6px; line-height: 1.4 }

.modal-actions { display: flex; gap: 12px; justify-content: flex-end; margin-top: 16px }

.btn { border: none; border-radius: 4px; padding: 8px 14px; font-weight: 600; cursor: pointer }
.btn-primary { background: #1976a9; color: #fff }
.btn-danger  { background: #c83d36; color: #fff }
</style>
