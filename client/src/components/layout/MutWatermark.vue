<template>
    <div aria-hidden="true" class="mut-watermark" data-testid="mut-watermark">
        <img
            alt=""
            class="mut-watermark__image"
            draggable="false"
            src="/img/mut-watermark.png"
        />
    </div>
</template>

<style scoped>
.mut-watermark {
    position: fixed;
    inset: 0;
    pointer-events: none;
    user-select: none;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
}

.mut-watermark__image {
    width: min(46vw, 460px);
    max-height: 46vh;
    object-fit: contain;
    opacity: 0.055;
}
</style>
