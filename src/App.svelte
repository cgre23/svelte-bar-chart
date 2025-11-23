<script>
  // Your data
  const data = [
    { label: 'Apples', value: 30 },
    { label: 'Bananas', value: 75 },
    { label: 'Oranges', value: 45 },
    { label: 'Grapes', value: 60 },
    { label: 'Mangoes', value: 90 }
  ];
  
  // Chart dimensions
  const width = 500;
  const height = 300;
  const barWidth = 60;
  const maxValue = Math.max(...data.map(d => d.value));
  
  // Simple scale function (converts data to pixels)
  function scaleY(value) {
    return (value / maxValue) * (height - 50);
  }

  let selectedBar = null;
  
  function selectBar(item) {
    selectedBar = item;
  }

</script>

<div class="chart-container">
  <h2>Fruit Sales</h2>
  
  <svg {width} {height}>
    {#each data as item, i}
      <g transform="translate({i * 90 + 40}, 0)">
        <!-- Bar -->
        <rect
          x="0"
          y={height - scaleY(item.value) - 30}
          width={barWidth}
          height={scaleY(item.value)}
          fill={selectedBar === item ? 'coral' : 'steelblue'}
          on:click={() => selectBar(item)}
          style="cursor: pointer;"
        />
        
        <!-- Value label on top of bar -->
        <text
          x={barWidth / 2}
          y={height - scaleY(item.value) - 35}
          text-anchor="middle"
          font-size="14"
        >
          {item.value}
        </text>
        
        <!-- Category label -->
        <text
          x={barWidth / 2}
          y={height - 10}
          text-anchor="middle"
          font-size="12"
        >
          {item.label}
        </text>
      </g>
    {/each}
  </svg>

  {#if selectedBar}
    <p>You selected: <strong>{selectedBar.label}</strong> with value <strong>{selectedBar.value}</strong></p>
  {/if}
</div>

<style>
  .chart-container {
    font-family: sans-serif;
    padding: 20px;
  }
  
  rect {
    transition: fill 0.3s ease;
  }
  
  rect:hover {
    fill: coral;
  }
  
  text {
    fill: white;
  }

  h2 {
    color: white;
  }

  p {
    color: white;
  }

</style>