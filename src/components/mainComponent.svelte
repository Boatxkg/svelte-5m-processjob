<script lang="ts">
    import Empty from '../assets/empty.svg';
    import { fly , fade } from 'svelte/transition'; 
    
    let a = 3 
    let isVisible = $state(true);
    let isStartProcess = $state(false);
</script>


<main class="container">
  <button onclick={() => isVisible = !isVisible} class="button">test</button>
  {#if isVisible}
    <section class="boxContent" in:fly={{ y: 20, duration: 500 }} out:fly={{ y: 20, duration: 500, delay:200 }}>
        <div class="leftSection" in:fly={{ y: -0, duration: 500 }} out:fade={{ duration: 500, delay:200 }}>
          <div class="headerName">
              <h1>Carrot</h1>
          </div>
          <div class="itemImageBox">
              <img src={Empty} alt="Empty" class="image">
              <p>0/60</p>
          </div>
          <div class="stateBlock">
            <p class="">E</p>
            <p class="">{isStartProcess ? 'หยุดการแปรรูป' : 'เริ่มการแปรรูป'}</p>
          </div>
        </div>
        <div class="rightSection" in:fly={{ x: -20, duration: 500 }} out:fly={{ x:-20, duration: 500, delay:200 }}>
            {#each Array(a) as item,index(index)}
                <div class="item" in:fly|global={{ y: 10, duration: 300, delay: index*80 }} out:fly|global={{y:10 , duration: 300 , delay: (a-1-index)*50 }}>
                    <img src={Empty} alt="Empty" class="image">
                </div>
            {/each}            
        </div>
    </section>
  {/if}
    
</main>

<style>

  .container{
    display: flex;
    justify-content: center;
    align-items: flex-end;
    height: 100vh;
    width: 100vw;
  }

  .button{
    position: absolute;
    top: 20rem;
  }

  .boxContent{
    display: flex;
    justify-content: center;
    align-items: center;
    width: auto;
    height: auto;
    /* border-radius: 10px; */
    margin-bottom: calc(50*var(--px));
  } 

  .rightSection{
    width: calc(448*var(--px));
    height: calc(170*var(--px));
    background: url(../assets/backgroundRight.webp);
    background-repeat: no-repeat;
    background-size: contain;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: calc(8*var(--px));
    overflow: hidden;
    /* background-color: rgba(255,255,255,0.2); */
  }
  
  .leftSection{
    width: calc(230*var(--px));
    height: calc(240*var(--px));
    background: url(../assets/backgroundLeft.webp);
    background-size: contain;
    background-repeat: no-repeat;
    display: flex;
    flex-direction: column;
    align-items: center;
    /* background-color: rgba(255,255,255,0.2); */
    z-index: 10;
    transform: translateX(calc(10*var(--px)));
  }

  .headerName{
    width: 100%;
    margin-top: calc(20*var(--px));
    height: calc(40*var(--px));
    /* background-color: rgba(255,255,255,0.2); */
    display: flex;
    justify-content: center;
    align-items: center;
    color: aliceblue;
    font-size: calc(12*var(--px));
  }

  .itemImageBox{
    width: calc(100*var(--px));
    height: calc(100*var(--px));
    /* background-color: rgba(255,255,255,0.2); */
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
  }

  .itemImageBox > .image{
    width: calc(50*var(--px));
    height: calc(50*var(--px));
    padding-bottom: calc(10*var(--px));
    /* background-color: rgba(255,255,255,0.2); */
  }

  .itemImageBox > p{
    position: absolute;
    color: #3AE998;
    font-size: calc(18*var(--px));
    font-weight: 600;
    bottom: calc(-25*var(--px));
  }

  .stateBlock{
    position: absolute;
    margin-left: calc(5*var(--px));
    bottom: calc(36 *var(--px));
    display: flex;
    width: calc(175*var(--px));
    height: calc(27*var(--px));
    gap: calc(7*var(--px));
    background: url(../assets/stateBackground.webp);
    background-repeat: no-repeat;
    background-size: contain;
    align-items: center;
  }

  .stateBlock > p:first-child{
    width: calc(30*var(--px));
    height: max-content;
    text-align: center;
    font-size: calc(18*var(--px));
    padding-bottom: calc(2*var(--px));
    font-weight: 600;
    color: aliceblue;
    background-color: rgba(255,255,255,0.2);
  }

  .stateBlock > p:last-child{
    width: calc(127.5*var(--px));
    font-size: calc(12*var(--px));
    text-align: center;
    color: aliceblue;
    font-weight: 500;
  }

  .item{
    width: calc(130*var(--px));
    height: calc(130*var(--px));
    background: linear-gradient(to top, #2A2F32 ,#3E4346);
    box-shadow: inset 0 0 calc(7*var(--px)) rgba(255,255,255,1);
    border-radius: calc(10*var(--px));
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .image{
    width: calc(50*var(--px));
    height: calc(50*var(--px));
  }
  
</style>