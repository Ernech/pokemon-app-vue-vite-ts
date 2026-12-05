<template>
    <div class="flex flex-wrap justify-between items-center gap-2 bg-slate-200 border-2 border-neutral-900 rounded-lg px-2.5 py-2 sm:p-2 mb-4">
        <div class="flex items-center gap-2">
            <span class="font-pixel text-xs sm:text-[15px] text-neutral-700 uppercase tracking-tight">Lives: </span>
            <div class="flex flex-row items-center gap-0.5 sm:gap-1">
                <img v-for="i in 5" :key="i" src="../../../assets/pokeball.png" alt="Pokeball"
                :class= "['w-6 h-6 sm:w-8 sm:h-8 object-contain transition-all duration-500 ease-in-out', 
                i <= lives ? 
                'brightness-100 opacity-100 drop-shadow-[2px_2px_0px_rgba(0,0,0,0.15)]' : 'brightness-0 opacity-40']">
            </div>
        </div>
        <div class="text-right">
            <span class="font-pixel text-sm sm:text-[20px] text-neutral-700 uppercase tracking-tight block">Score: {{score}}</span>
          
        </div>
    </div>
    
</template>
<script lang="ts", setup>
import { usePokemons } from '../composables/usePokemonsForQuiz';

const {lives,score}= usePokemons()
</script>