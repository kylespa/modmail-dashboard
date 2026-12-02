<template>
  <div class="section">
    <p class="section-title">{{ category[0] }}</p>
    <div class="settings">
      <div v-for="setting in category[2]" :key="setting[1]" class="setting m-5"
      :class="{ 'flex items-center justify-between': setting[3].type === Boolean }">
        <div>
          <p class="setting-title text-lg">{{ setting[0] }}</p>
          <p class="setting-desc mt-1" v-html="setting[2]"></p>
        </div>
        <boolean-input v-if="setting[3].type === Boolean" class="flex-no-shrink ml-4" :initial="settings[setting[1]]"
        :setting="setting[1]" @change="changeSetting"/>
        <div v-else class="mt-4">
          <number-input v-if="setting[3].type === Number" :initial="settings[setting[1]]" :setting="setting[1]"
          :min="setting[3].min" :max="setting[3].max" @change="changeSetting"/>
          <string-input v-if="setting[3].type === String" :initial="settings[setting[1]]" :setting="setting[1]"
          :min="setting[3].min" :max="setting[3].max" @change="changeSetting"/>
          <radio-input v-if="setting[3].type === 'radio'" :initial="settings[setting[1]]" :setting="setting[1]"
          :options="setting[3].options" @change="changeSetting"/>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import NumberInput from '@/components/Inputs/Number.vue'
import StringInput from '@/components/Inputs/String.vue'
import BooleanInput from '@/components/Inputs/Boolean.vue'
import RadioInput from '@/components/Inputs/Radio.vue'

export default {
  components: {
    NumberInput, StringInput, BooleanInput, RadioInput
  },
  props: {
    category: { type: Array, required: true },
    settings: { type: Object, required: true }
  },
  emits: ['changeSetting'],
  methods: {
    changeSetting (setting, value) {
      this.$emit('changeSetting', setting, value)
    }
  }
}
</script>

<style lang="scss" scoped>
@import '@/variables.scss';

.setting-desc {
  @include themify {
    color: themed('text-muted');
  }
}
</style>
