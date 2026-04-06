<template>
  <div class="bubble-container">
    <div class="counter">残り {{ bubbleCount }} 個</div>
    <div class="title">
      <span
        v-for="(char, i) in 'Shino Namima'"
        :key="i"
        class="title-char"
        :style="{ animationDelay: `${i * 0.18}s` }"
        >{{ char }}</span
      >
    </div>
    <div
      v-for="(bubble, index) in bubbles"
      :key="index"
      class="bubble"
      :style="bubble.style"
    ></div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      bubbleCount: 180,
      timer: null,
    };
  },

  computed: {
    bubbles() {
      return Array.from({ length: this.bubbleCount }).map(() => {
        const size = Math.random() * 8 + 4;
        const left = Math.random() * 100;
        const riseDuration = Math.random() * 4 + 6;
        const delay = Math.random() * -15;

        return {
          style: {
            width: size + "px",
            height: size + "px",
            left: left + "%",
            animationDuration: `${riseDuration}s`,
            animationDelay: `${delay}s`,
          },
        };
      });
    },
  },

  mounted() {
    this.timer = setInterval(() => {
      if (this.bubbleCount > 0) {
        this.bubbleCount--;
      } else {
        clearInterval(this.timer);
      }
    }, 86400000);
  },

  beforeUnmount() {
    clearInterval(this.timer);
  },
};
</script>

<style scoped>
.bubble-container {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
  background: linear-gradient(to bottom, #001a2a, #000d1a);
}

.title {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  display: flex;
  gap: 4px;
  z-index: 10;
  pointer-events: none;
}

.title-char {
  font-size: 96px;
  font-weight: 700;
  font-family: serif;
  color: rgba(255, 255, 255, 0.15);
  text-shadow: 0 0 30px rgba(100, 200, 255, 0.4),
    0 0 60px rgba(100, 200, 255, 0.15);
  letter-spacing: 0.05em;
  animation: float-char ease-in-out infinite 3s;
  will-change: transform;
}

@keyframes float-char {
  0% {
    transform: translateY(0px) rotate(-1deg);
  }
  30% {
    transform: translateY(-12px) rotate(1deg);
  }
  60% {
    transform: translateY(-6px) rotate(-0.5deg);
  }
  100% {
    transform: translateY(0px) rotate(-1deg);
  }
}

.counter {
  position: absolute;
  top: 16px;
  right: 20px;
  color: rgba(255, 255, 255, 0.5);
  font-size: 14px;
  z-index: 10;
  font-family: sans-serif;
}

.bubble {
  position: absolute;
  top: 110vh;
  border-radius: 50%;
  background: radial-gradient(
    circle at 35% 35%,
    rgba(255, 255, 255, 0.85),
    rgba(180, 220, 255, 0.3) 50%,
    rgba(100, 180, 255, 0.05)
  );
  box-shadow: inset -2px -2px 4px rgba(255, 255, 255, 0.4),
    0 0 8px rgba(100, 200, 255, 0.3);
  will-change: transform, opacity;
  animation: rise-drift linear infinite;
}

@keyframes rise-drift {
  0% {
    transform: translateY(0) translateX(0) scale(1);
    opacity: 0;
  }
  5% {
    opacity: 0.8;
  }
  50% {
    transform: translateY(-55vh) translateX(12px) scale(0.75);
  }
  90% {
    opacity: 0.5;
  }
  100% {
    transform: translateY(-120vh) translateX(0) scale(0.4);
    opacity: 0;
  }
}
</style>
