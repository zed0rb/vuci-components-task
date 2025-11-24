<template>
  <div class="page">
    <vuci-form
      :key="formVersion"
      ref="form"
      :uci-config="cfg"
    >
      <vuci-typed-section
        :key="listVersion"
        ref="ifaceTyped"
        type="interface"
        :columns="columns"
        class="iface-table"
        :addremove="false"
      >
        <template v-slot:ifname="{ s }">
          <vuci-form-item-dummy :uci-section="s" name="ifname" />
        </template>
        <template v-slot:address="{ s }">
          <vuci-form-item-dummy :uci-section="s" name="address" />
        </template>
        <template v-slot:netmask="{ s }">
          <vuci-form-item-dummy :uci-section="s" name="netmask" />
        </template>
        <template v-slot:actions="{ s, self }">
          <div class="row-actions">
            <button type="button" class="btn btn-primary" @click="openEdit(s)">Edit</button>
            <button type="button" class="btn btn-danger"  @click="openDelete(s, self)">Delete</button>
          </div>
        </template>
      </vuci-typed-section>

      <CreateInterface
        :config="cfg"
        :get-names-fn="getExistingIfnames"
        @created="onCreated"
      />

      <ConfirmDialog
        :open.sync="deleteConfirm.open"
        title="Delete interface"
        :message="`<b>Delete “${deleteConfirm.ifname}”</b>? This removes the section from the configuration.`"
        confirmText="Delete"
        cancelText="Cancel"
        :danger="true"
        @confirm="performDelete"
      />

      <template v-slot:footer><div style="display:none"></div></template>
    </vuci-form>

    <EditInterfaceModal
      :open.sync="editModal.open"
      :sid="editModal.sid"
      :config="cfg"
      @applied="refreshList"
    />
  </div>
</template>

<script>
import ConfirmDialog from './components/ConfirmDialog.vue'
import EditInterfaceModal from './components/EditInterfaceModal.vue'
import CreateInterface from './components/CreateInterface.vue'

export default {
  name: 'VuciInterfaces',
  components: { ConfirmDialog, EditInterfaceModal, CreateInterface },
  data () {
    return {
      columns: [
        { name: 'ifname', label: 'Interface name' },
        { name: 'address', label: 'Address' },
        { name: 'netmask', label: 'Netmask' },
        { name: 'actions', label: '' }
      ],
      cfg: 'vuci-components-task',
      editModal: { open: false, sid: '' },
      deleteConfirm: { open: false, sid: '', ifname: '', sectionCtl: null },
      formVersion: 0,
      listVersion: 0
    }
  },
  methods: {
    getSid (s) { return s && (s['.name'] || s['.sid'] || s.sid || s.name || '') },
    getExistingIfnames () {
      const ctl = this.$refs.ifaceTyped
      if (!ctl || !ctl.sections) return []
      return ctl.sections.map(sec => String(sec.ifname || '').trim()).filter(Boolean)
    },

    async reloadFormOnly () {
      const form = this.$refs.form
      await form.load()
    },

    async refreshList () {
      await this.reloadFormOnly()
      this.bumpKeys()
      await this.$nextTick()
    },

    bumpKeys () { this.formVersion += 1; this.listVersion += 1 },

    openEdit (s) { this.editModal = { open: true, sid: this.getSid(s) } },

    openDelete (s, sectionCtl) {
      this.deleteConfirm = { open: true, sid: this.getSid(s), ifname: s.ifname || '', sectionCtl }
    },
    async performDelete () {
      const { sid } = this.deleteConfirm
      if (!sid) { this.deleteConfirm.open = false; return }
      try {
        await this.$uci.del(this.cfg, sid)
        await this.$uci.save(this.cfg)
        await this.$uci.apply(this.cfg)
        await this.refreshList()
      } finally {
        this.deleteConfirm.open = false
      }
    },
    async onCreated ({ name }) {
      await this.reloadFormOnly()
      const sections = this.$uci.sections(this.cfg, 'interface')
      const found = sections.find(
        sec => String(sec.ifname || '').trim().toLowerCase() === String(name || '').trim().toLowerCase()
      )
      if (found) {
        this.editModal = { open: true, sid: found['.name'] }
      } else {
        await this.refreshList()
      }
    }
  }
}
</script>

<style scoped>
.page { padding: 24px }
.row-actions { display: flex; gap: 12px; justify-content: flex-end }
.btn { border: none; border-radius: 4px; padding: 8px 14px; font-weight: 600; cursor: pointer }
.btn-primary { background: #1976a9; color: #fff }
.btn-danger  { background: #c83d36; color: #fff }
</style>
