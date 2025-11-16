<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Prakiraan Cuaca Di Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <div v-if="loading">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Loading data...</p>
      </div>

      <div class="wrapper" v-else>
        
        <div v-for="(items, tanggal) in groupedData" :key="tanggal" class="tanggal-group">
          <h2 class="tanggal-title">{{ tanggal }}</h2>

          <ion-list>
            <ion-item v-for="(ietm, index) in items" :key="index">
              <ion-label>
                <p>{{ ietm.waktu }}</p>
              </ion-label>

              <div style="margin-left: auto; font-weight: bold;">
                {{ ietm.temp }}&deg;C
              </div>
            </ion-item>
          </ion-list>
        </div>

      </div>
    </ion-content>
  </ion-page>
</template>

<script>
import axios from "axios";
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
  IonSpinner
} from "@ionic/vue";

export default {
  name: "HomePage",
  components: {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonList,
    IonItem,
    IonLabel,
    IonSpinner
  },

  data() {
    return {
      groupedData: {},
      loading: true
    };
  },

  async mounted() {
    try {
      const url =
        "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

      const response = await axios.get(url);

      const times = response.data.hourly.time;
      const temps = response.data.hourly.temperature_2m;

      let tempGroup = {};

      times.forEach((t, i) => {
        const dateObj = new Date(t);

        const tanggal = dateObj.toLocaleDateString("id-ID", {
          day: "2-digit",
          month: "long",
          year: "numeric"
        });

        const waktu = dateObj.toLocaleTimeString("id-ID", {
          hour: "2-digit",
          minute: "2-digit"
        });

        if (!tempGroup[tanggal]) {
          tempGroup[tanggal] = [];
        }

        tempGroup[tanggal].push({
          waktu,
          temp: temps[i]
        });
      });

      this.groupedData = tempGroup;
    } catch (error) {
      console.log("Error:", error);
    }

    this.loading = false;
  }
};
</script>

<style>
.wrapper {
  max-width: 700px;
  margin: 0 auto;
  padding-top: 10px;
}

.tanggal-title {
  font-size: 20px;
  font-weight: bold;
  margin-top: 25px;
  margin-bottom: 10px;
}
</style>