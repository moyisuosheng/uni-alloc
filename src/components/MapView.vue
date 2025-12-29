<template>
  <div id="map"></div>
</template>

<script setup>
import { PointLayer, Scene } from '@antv/l7';
import { TencentMap } from '@antv/l7-maps';

const scene = new Scene({
  id: 'map',
  map: new TencentMap({
    style: 'style1',
    center: [107.054293, 35.246265],
    zoom: 4.056,
  }),
});

scene.on('loaded', () => {
  fetch('https://gw.alipayobjects.com/os/basement_prod/337ddbb7-aa3f-4679-ab60-d64359241955.json')
    .then((res) => res.json())
    .then((data) => {
      data.features = data.features.filter((item) => {
        return item.properties.capacity > 800;
      });
      const pointLayer = new PointLayer({})
        .source(data)
        .shape('circle')
        .size('capacity', [0, 16])
        .color('capacity', ['#34B6B7', '#4AC5AF', '#5FD3A6', '#7BE39E', '#A1EDB8', '#CEF8D6'])
        .active(true)
        .style({
          opacity: 0.5,
          strokeWidth: 0,
        });

      scene.addLayer(pointLayer);
    });
});

</script>

<style scoped>
::-webkit-scrollbar {
  display: none;
}

html,
body {
  overflow: hidden;
  margin: 0;
}

#map {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 100%;
}
</style>

