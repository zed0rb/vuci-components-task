<template>
  <transition name="fade">
    <div
      v-if="open"
      class="modal-backdrop"
      tabindex="-1"
      ref="backdrop"
      role="presentation"
      @keydown.esc.prevent="close"
      @click.self="close"
    >
      <div class="modal-card" role="dialog" aria-modal="true">
        <vuci-form
          ref="modalForm"
          :uci-config="config"
          :show-actions="true"
          @applied="onApplied"
        >
          <vuci-named-section
            v-if="sid"
            ref="named"
            :uci-config="config"
            type="interface"
            :name="sid"
            v-slot="{ s }"
          >
            <div class="modal-title">
              <h4>Interface {{ (s && s.ifname) }}</h4>
            </div>
            <div class="hr"></div>

            <div class="modal-body">
              <vuci-form-item-select
                label="Protocol"
                :key="`proto-${sid}`"
                name="proto"
                :uci-section="s"
                :options="['static','dhcp']"
                @change="onProtoChange"
              />

              <vuci-form-item-input
                required
                label="Address"
                name="address"
                :uci-section="s"
                rules="ip4addr"
                depend="proto == 'static'"
                placeholder="192.168.1.15"
              />
              <vuci-form-item-input
                required
                label="Netmask"
                name="netmask"
                :uci-section="s"
                rules="netmask4"
                depend="proto == 'static'"
                placeholder="255.255.255.0"
              />
              <vuci-form-item-input
                label="Gateway"
                name="gateway"
                :uci-section="s"
                rules="ip4addr"
                depend="proto == 'static'"
                placeholder="192.168.1.254"
              />

              <div class="dns-row">
                <vuci-form-item-list
                  label="DNS"
                  name="dns"
                  :uci-section="s"
                  rules="ip4addr"
                  placeholder="8.8.8.8"
                />
              </div>
            </div>
          </vuci-named-section>

          <template #footer>
            <div class="modal-actions">
              <button type="button" class="btn btn-primary" @click="applyFromFooter">Save</button>
              <button type="button" class="btn btn-danger"  @click="close">Cancel</button>
            </div>
          </template>
        </vuci-form>
      </div>
    </div>
  </transition>
</template>

<script>
export default {
  name: 'EditInterfaceModal',
  props: {
    open: { type: Boolean, default: false },
    sid: { type: String, default: '' },
    config: { type: String, default: 'vuci-components-task' }
  },
  watch: {
    open: function (v) { v ? this.onOpen() : this.onClose() }
  },
  mounted: function () { if (this.open) this.onOpen() },
  methods: {
    onOpen: function () {
      this._prevActive = document.activeElement || null
      document.body.classList.add('edit-interface-open')
      this.$nextTick(() => {
        var el = this.$refs.backdrop
        if (el && typeof el.focus === 'function') el.focus()
      })
      document.body.style.overflow = 'hidden'
    },

    onClose: function () {
      document.body.style.overflow = ''
      document.body.classList.remove('edit-interface-open')
      this._prevActive.focus()
    },

    close: function () {
      this.$emit('update:open', false)
      this.$emit('closed')
    },

    applyFromFooter: function () {
      var f = this.$refs.modalForm
      f.apply()
    },

    async onApplied () {
      this.$emit('applied')
      this.close()
    },

    async onProtoChange (payload) {
      var value
      if (payload && typeof payload === 'object') {
        if (typeof payload.model !== 'undefined') {
          value = payload.model
        } else if (typeof payload.value !== 'undefined') {
          value = payload.value
        } else {
          value = payload
        }
      } else {
        value = payload
      }

      var v = this.normalizeProto(value)
      if (v === 'dhcp' && this.sid && this.$uci) {
        try {
          await this.$uci.set(this.config, this.sid, 'address', '')
          await this.$uci.set(this.config, this.sid, 'netmask', '')
          await this.$uci.set(this.config, this.sid, 'gateway', '')
        } catch (e) {
          // ignore
        }
      } else {
        this.$uci.reset()
      }
    },

    normalizeProto: function (val) {
      if (val && typeof val === 'string') return String(val).toLowerCase()
      if (val && typeof val === 'object') {
        var s = (val.value || val.label || val.text || '').toString().toLowerCase()
        return s
      }
      return ''
    }
  }
}
</script>

<style>
.edit-interface-open .ant-select-dropdown { z-index: 100002 !important; }
</style>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: opacity .12s linear }
.fade-enter, .fade-leave-to { opacity: 0 }

.modal-backdrop{
  position:fixed; inset:0; background:rgba(0,0,0,.35);
  display:flex; align-items:center; justify-content:center;
  z-index:100001; pointer-events:auto; outline:none;
}
.modal-card{
  background:#fff;
  width:520px; max-width:92vw; padding:16px 16px 12px;
  display:flex; flex-direction:column;
}
.modal-title{ display:flex; align-items:center; justify-content:space-between; gap:12px; margin-bottom:8px }
.hr{height:1px; background:#e6e6e6; margin:8px 0 12px}

.modal-body{ display:grid; row-gap:12px }
.dns-row{ margin-top:4px }

.modal-actions{
  display:flex; justify-content:center; gap:24px; margin-top:12px;
}
.btn { border: none; border-radius: 4px; padding: 8px 14px; font-weight: 600; cursor: pointer }
.btn-primary { background: #1976a9; color: #fff }
.btn-danger  { background: #c83d36; color: #fff }
</style>
