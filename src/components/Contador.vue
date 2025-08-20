<template>
    <div>
        <h2>contador</h2>
        <p>{{ state.count }} y el doble {{ state.double }}</p>
        <button  @clik="">Aumentar</button>
    </div>
</template>

<script>
import {reactive, computed} from "@vue/compositian-api";
export default {

    setup(){
        const state = reactive({
            count: 0,
            double: computed(() => state.count * 2)
        })
        const incrementar = () => {
            state.count ++
        }
        return {state, incrementar}
    }
}
</script>