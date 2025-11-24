<template>
  <div class="creator">
    <label class="creator-label">Interface name</label>

    <div class="input-wrap">
      <input
        v-model.trim="name"
        class="input"
        :class="{ 'input-invalid': !!errorText }"
        placeholder="e.g., eth1"
        @input="validateLive"
        @keyup.enter="onCreate"
      />
      <small v-if="errorText" class="error">{{ errorText }}</small>
    </div>

    <button
      type="button"
      class="btn btn-primary"
      :disabled="submitting || !name || !!errorText"
      @click="onCreate"
    >
      {{ submitting ? 'Creating…' : 'Create' }}
    </button>
  </div>
</template>

<script>
export default {
  name: 'CreateInterface',
  props: {
    config: { type: String },
    type: { type: String, default: 'interface' },
    getNamesFn: { type: Function, required: true },
    caseInsensitive: { type: Boolean, default: true }
  },
  data () {
    return {
      name: '',
      errorText: '',
      submitting: false
    }
  },
  methods: {
    norm (s) {
      const v = String(s == null ? '' : s).trim()
      return this.caseInsensitive ? v.toLowerCase() : v
    },
    uniqError (val) {
      const v = this.norm(val)
      if (!v) return 'Interface name is required'
      const names = (this.getNamesFn && this.getNamesFn()) || []
      const exists = names.some(n => this.norm(n) === v)
      return exists ? 'Interface name already exists' : ''
    },
    validateLive () {
      this.errorText = this.uniqError(this.name) || ''
    },
    async onCreate () {
      const err = this.uniqError(this.name)
      if (err) { this.errorText = err; return }

      this.errorText = ''
      this.submitting = true
      try {
        if (!this.$uci || typeof this.$uci.add !== 'function') {
          throw new Error('UCI add API is not available')
        }

        const sid = await this.$uci.add(this.config, this.type)
        await this.$uci.set(this.config, sid, 'ifname', String(this.name || '').trim())
        await this.$uci.set(this.config, sid, 'proto', 'static')
        await this.$uci.save(this.config)
        await this.$uci.apply(this.config)
        this.$emit('created', { name: this.name, sid })

        this.name = ''
        this.errorText = ''
      } catch (e) {
        const msg = String(e && e.message ? e.message : e) || 'Failed to create interface'
        this.errorText = msg
      } finally {
        this.submitting = false
      }
    }
  }
}
</script>

<style scoped>
.creator { display: grid; grid-template-columns: 160px 320px 120px; gap: 12px; align-items: start; padding: 16px 0 8px }
.creator-label { color: #000; font-weight: 700 }
.input-wrap { display: flex; flex-direction: column; gap: 6px }
.input { width: 100%; color: #000; background: #dfdfdf; border: 1px solid #c8c8c8; border-radius: 3px; padding: 8px 10px; outline: none }
.input:focus { background: #f2f2f2; border-color: #9a9a9a }
.input-invalid { border-color: #c83d36; background: #ffecec }
.error { color: #c83d36; font-size: 12px; line-height: 1.2 }
.btn { border: none; border-radius: 4px; padding: 8px 14px; font-weight: 600; cursor: pointer }
.btn-primary { background: #1976a9; color: #fff }
.btn:disabled { opacity: .6; cursor: not-allowed }
</style>
