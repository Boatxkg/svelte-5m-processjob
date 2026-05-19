<script lang="ts">
    import { onMount } from 'svelte';
    import MainComponent from './components/mainComponent.svelte';

    function handleMessage(event:MessageEvent){
        const data  = event?.data;
    }

    onMount(()=>{
      window.addEventListener('message', handleMessage);
      return () => {
        window.removeEventListener('message', handleMessage);
      } 
    })
</script>

<MainComponent />