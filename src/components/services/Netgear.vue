<template>
  <Generic :item="item">
    <template #subtitle>
      <div class="netgear-layout">
        <div class="netgear-grid" :class="{ err: serverError }">
          <div
            v-for="port in portList"
            :key="port.number"
            class="netgear-port"
            :class="{ dim: port.tone === 'info' }"
            :title="`Port ${port.number}: ${port.speedLabel}`"
            :aria-label="`Port ${port.number}: ${port.speedLabel}`"
          >
            <span>{{ port.number }}</span>
            <span class="netgear-dot" :class="port.tone"></span>
          </div>
        </div>

        <div class="netgear-auto-reset">
          <span class="netgear-auto-label">AUTO</span>

          <button
            class="netgear-toggle"
            :class="{
              enabled: autoResetPort1 === true,
              disabled: autoResetPort1 === false,
            }"
            :disabled="autoResetPort1 === null || autoResetBusy"
            :aria-pressed="autoResetPort1 === true"
            :title="
              autoResetPort1 === true
                ? 'Wyłącz automatyczny reset Portu 1'
                : 'Włącz automatyczny reset Portu 1'
            "
            @click="toggleAutoReset"
          >
            <span class="netgear-toggle-knob"></span>
          </button>

          <span
            class="netgear-auto-state"
            :class="{
              on: autoResetPort1 === true,
              off: autoResetPort1 === false,
              err: autoResetError || serverError,
            }"
            aria-live="polite"
          >
            {{
              autoResetError
                ? "ERR"
                : autoResetPort1 === true
                  ? "ON"
                  : autoResetPort1 === false
                    ? "OFF"
                    : "—"
            }}
          </span>
        </div>

        <div v-if="portSummary" class="netgear-updated" :title="portSummary">
          {{ portSummary }}
        </div>
      </div>
    </template>
  </Generic>
</template>

<script>
import Generic from "./Generic.vue";
import service from "@/mixins/service.js";

// card-contract: off fetch errors -- the toggle lives on the lighttpd-proxied /netgear/api route (127.0.0.1:8765), outside the item endpoint that serves status.json; every port dot already shows UNKNOWN on failure, so no connection badge is shown
export default {
  name: "Netgear",
  mixins: [service],

  components: {
    Generic,
  },

  data: () => ({
    ports: null,
    serverError: null,
    autoResetPort1: null,
    autoResetBusy: false,
    autoResetError: false,
  }),

  computed: {
    portSummary() {
      if (this.serverError === true || !this.ports) {
        return null;
      }

      let active = 0;
      let unknown = 0;
      const degraded = [];

      for (const port of this.portList) {
        if (port.tone === "success") {
          active += 1;
        } else if (port.tone === "info") {
          unknown += 1;
        } else if (port.tone === "warning") {
          degraded.push(`P${port.number} ${port.speedLabel}`);
        } else if (port.tone === "danger") {
          degraded.push(`P${port.number} wył.`);
        }
      }

      const parts = [];
      if (active > 0) {
        parts.push(`${active}× aktywne`);
      }
      parts.push(...degraded);
      if (unknown > 0) {
        parts.push(`${unknown}× nieznane`);
      }
      return parts.join(" · ");
    },

    portList() {
      return Array.from({ length: 8 }, (_, index) => {
        const number = index + 1;
        const port = this.ports?.[String(number)];

        if (
          this.serverError === true ||
          !port ||
          !["on", "off"].includes(port.status)
        ) {
          return {
            number,
            tone: "info",
            speedLabel: "UNKNOWN",
          };
        }

        if (port.status === "off") {
          return {
            number,
            tone: "danger",
            speedLabel: "OFF",
          };
        }

        const speed = Number(port.connection_speed);

        if (speed === 1000) {
          return {
            number,
            tone: "success",
            speedLabel: "1000 Mbps",
          };
        }

        if (speed === 100 || speed === 10) {
          return {
            number,
            tone: "warning",
            speedLabel: `${speed} Mbps`,
          };
        }

        return {
          number,
          tone: "info",
          speedLabel: "UNKNOWN",
        };
      });
    },
  },

  methods: {
    fetchData() {
      return this.load(
        this.fetch("status.json", { cache: "no-store" })
          .then((data) => {
            // Only an unparseable payload takes the whole tile down. A single
            // bad port degrades to UNKNOWN on its own, because portList
            // validates every entry per port.
            if (
              !data ||
              typeof data.ports !== "object" ||
              data.ports === null
            ) {
              throw new Error("Nieprawidłowa odpowiedź NETGEAR API");
            }

            this.ports = data.ports;

            this.autoResetPort1 =
              typeof data.auto_reset_port1 === "boolean"
                ? data.auto_reset_port1
                : null;

            this.serverError = false;
            // A fresh successful poll supersedes an earlier failed toggle.
            this.autoResetError = false;
          })
          .catch((error) => {
            this.ports = null;
            this.serverError = true;
            throw error;
          }),
      );
    },

    async toggleAutoReset() {
      if (this.autoResetBusy || this.autoResetPort1 === null) {
        return;
      }

      this.autoResetBusy = true;
      this.autoResetError = false;

      try {
        const response = await fetch("/netgear/api/toggle", {
          method: "POST",
          cache: "no-store",
        });

        if (!response.ok) {
          throw new Error("Błąd przełączania auto-reset");
        }

        const data = await response.json();

        if (typeof data.auto_reset_port1 !== "boolean") {
          throw new Error("Nieprawidłowa odpowiedź API");
        }

        this.autoResetPort1 = data.auto_reset_port1;
        this.autoResetError = false;
      } catch (error) {
        // A failed toggle must not leave the old state looking applied.
        this.autoResetError = true;
        console.error("Netgear toggle:", error);
      } finally {
        this.autoResetBusy = false;
      }
    },
  },
};
</script>

<style scoped>
.netgear-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: center;
  gap: 8px;
}

/* Lifted above the whole-card .card-link overlay so each port keeps its
   native title tooltip and hover feedback for mouse users. */
.netgear-grid {
  position: relative;
  z-index: 3;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  grid-auto-rows: clamp(22px, 28vw, 28px);
  gap: 4px;
}

/* A failed refresh dims the whole grid so "no data" never reads as
   "switch up, every port genuinely unknown". */
.netgear-grid.err {
  opacity: 0.55;
}

.netgear-port {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  min-width: 0;
  font-size: 0.75rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  border: none;
  border-radius: 4px;
  background: rgba(127, 127, 127, 0.08);
}

.netgear-port:hover {
  background: rgba(127, 127, 127, 0.18);
}

/* Unknown ports recede so the live ones carry the eye at a glance, but
   stay readable on the dark theme; the hollow dot carries the state. */
.netgear-port.dim {
  opacity: 0.8;
}

.netgear-dot {
  display: inline-block;
  width: 7px;
  height: 7px;
  min-width: 7px;
  min-height: 7px;
  border-radius: 50%;
  flex-shrink: 0;
}

/* Shape-coded like the theme status dots: filled = ok, ring = off,
   diamond = degraded, hollow = unknown, so the grid stays readable in
   grayscale and for colour-blind eyes. */
.netgear-dot.success {
  background-color: var(--status-online);
  box-shadow: 0 0 2px 1px var(--status-online);
}

.netgear-dot.warning {
  background-color: var(--status-warning);
  border-radius: 2px;
  transform: rotate(45deg);
}

.netgear-dot.danger {
  background-color: transparent;
  border: 2px solid var(--status-offline);
}

.netgear-dot.info {
  background-color: transparent;
  border: 1.5px solid var(--status-unknown);
}

.netgear-auto-reset {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  min-width: 40px;
}

.netgear-auto-label {
  font-size: 0.75rem;
  font-weight: 700;
  opacity: 0.65;
}
.netgear-toggle {
  display: flex;
  align-items: center;
  width: 30px;
  height: 17px;
  padding: 2px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: background-color 0.2s;
  flex-shrink: 0;
}

.netgear-toggle.enabled {
  background: var(--status-online);
}

.netgear-toggle.disabled {
  background: var(--status-unknown);
}

.netgear-toggle-knob {
  display: block;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: white;
  transition: transform 0.2s;
  flex-shrink: 0;
}

.netgear-toggle.enabled .netgear-toggle-knob {
  transform: translateX(13px);
}

.netgear-toggle:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.netgear-auto-state {
  font-size: 0.75rem;
  font-weight: 700;
}

.netgear-auto-state.on {
  color: var(--status-online);
}

.netgear-auto-state.off {
  color: var(--status-unknown);
}

.netgear-auto-state.err {
  color: var(--status-offline);
}

/* One footer line carries the port summary at readable contrast on both
   themes. Failed refreshes need no text: the dimmed grid of hollow dots
   already reads as "no data". Narrow tiles wrap the summary instead of
   clipping it mid-glyph; the title attribute keeps the full text on hover. */
.netgear-updated {
  grid-column: 1 / -1;
  font-size: 0.75rem;
  opacity: 0.75;
  text-align: left;
  font-variant-numeric: tabular-nums;
  white-space: normal;
  overflow-wrap: break-word;
}

/* On a failed refresh the port numerals recede further than the dots, so
   eight hollow glyphs never read as eight genuinely unknown ports. */
.netgear-grid.err .netgear-port > span:first-child {
  opacity: 0.35;
}

/* Phones keep the tile narrow; give the footer rows breathing room so the
   timestamp never reads clipped against the bottom edge. */
@media (max-width: 480px) {
  .netgear-layout {
    row-gap: 8px;
    padding-block-end: 4px;
  }
}

/* Bigger switch on touch devices so the tap target clears 40px. */
/* Touch devices need a 44px tap target in both axes; the switch scales up
   instead of relying on an overlay, which the card contract forbids. */
@media (pointer: coarse) {
  .netgear-toggle {
    width: 64px;
    height: 44px;
    padding: 4px;
    border-radius: 22px;
  }
  .netgear-toggle-knob {
    width: 36px;
    height: 36px;
  }
  .netgear-toggle.enabled .netgear-toggle-knob {
    transform: translateX(20px);
  }
}
</style>
