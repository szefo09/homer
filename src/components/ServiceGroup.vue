<template>
  <!-- Vertical layout: Group container wrapper -->
  <div v-if="isVertical" :class="['column', columnClass]" :style="accentStyle">
    <GroupHeader v-if="group.name" :group="group" class="group-title" />
    <Service
      v-for="(item, index) in group.items"
      :key="`srv-${groupIndex}-${index}-${item.name || item.type}`"
      :item="item"
      :proxy="proxy"
      :class="item.class || group.class"
    />
  </div>

  <!-- Horizontal layout: Direct rendering -->
  <template v-else>
    <GroupHeader
      v-if="group.name"
      :key="`header-${groupIndex}`"
      :group="group"
      :style="accentStyle"
      class="column is-full group-title"
    />
    <Service
      v-for="(item, index) in group.items"
      :key="`srv-${groupIndex}-${index}-${item.name || item.type}`"
      :item="item"
      :proxy="proxy"
      :style="accentStyle"
      :class="['column', columnClass, `${item.class || group.class || ''}`]"
    />
  </template>
</template>

<script>
import Service from "./Service.vue";
import GroupHeader from "./GroupHeader.vue";

export default {
  name: "ServiceGroup",
  components: {
    Service,
    GroupHeader,
  },
  computed: {
    columnClass() {
      const n = Number(this.columns);
      return Number.isInteger(n) && n > 0 && 12 % n === 0
        ? `is-${12 / n}`
        : "is-auto";
    },
    // A group may carry its own accent, so a theme can colour sections by what
    // they are rather than by their position. Themes read --szefo-accent.
    accentStyle() {
      const color = this.group.color;
      return typeof color === "string" && color.trim()
        ? { "--szefo-accent": color.trim() }
        : {};
    },
  },
  props: {
    group: {
      type: Object,
      required: true,
    },
    isVertical: {
      type: Boolean,
      default: false,
    },
    proxy: {
      type: Object,
      default: null,
    },
    columns: {
      type: [String, Number],
      required: true,
    },
    groupIndex: {
      type: Number,
      required: true,
    },
  },
};
</script>
