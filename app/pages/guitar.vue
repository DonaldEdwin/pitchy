<template>
  <div>pitch ...</div>
</template>

<script setup>
const context = new AudioContext();

setupContext();

async function setupContext() {
  const guitar = await getGuitar();

  if (context.state === "suspended") {
    context.resume();
  }

  const source = context.createMediaStreamSource(guitar);
  source.connect(context.destination);
}

function getGuitar() {
  return navigator.mediaDevices.getUserMedia({
    audio: {
      echoCancellation: false,
      autoGainControl: false,
      noiseSuppression: false,
      latency: 0,
    },
  });
}
</script>
