<script setup>
import { ref } from 'vue'
import Invitation from './components/Invitation.vue'
import AudioBar from './components/AudioBar.vue'

// Configuration de l'invitation
const weddingData = {
  groom: "Oumar",
  bride: "Yasmina",
  bg: "/invite-bg.png",
  topDeco: "/invite-top.png",
  bottomDeco: "/invite-bottom.png",
  floralDeco: "/floral.png",
  couplePhoto: "/couple.png",
  frame: "/photo-frame.png",
  
  dayName: "SAMEDI",
  dayNumber: "24",
  time: "15:30",
  month: "Janvier",
  year: "2026",
  
  venue: "Mosquée de Bassinko, Ouagadougou",
  rsvp: "76 71 49 35",
  
  program: {
    groomFamily: "KONE",
    brideFamily: "ZIDA",
    date: "24 Janvier 2026",
    time: "15h30",
    mosqueName: "Mosquée de Bassinko",
    receptionPlace: "Domicile de la mariée",
    mosqueIcon: "/mosque.png",
    homeIcon: "/home.png",
  },
  
  dateISO: "2026-01-24T15:30:00",
  
  locations: [
    {
      title: "Mosquée de Bassinko (arriver à la station OTAM à droite, tournez à gauche)",
      address: "Ouagadougou, Burkina Faso",
      embed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3900.0!2d-1.5!3d12.3!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMTLCsDE4JzAwLjAiTiAxwrAzMCcwMC4wIlc!5e0!3m2!1sfr!2sbf!4v1234567890",
      openLink: "https://maps.google.com/?q=12.3,-1.5"
    },
    {
      title: "Domicile de la mariée",
      address: "Ouagadougou, Burkina Faso",
      embed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3900.0!2d-1.5!3d12.3!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMTLCsDE4JzAwLjAiTiAxwrAzMCcwMC4wIlc!5e0!3m2!1sfr!2sbf!4v1234567890",
      openLink: "https://maps.google.com/?q=12.3,-1.5"
    }
  ]
}
</script>

<template>
  <div>
    <!-- Affichage direct de la carte d'invitation -->
    <Invitation v-bind="weddingData" />
    
    <!-- Lecteur audio -->
    <AudioBar
      src="/music.mp3"
      title="Lynda - je te donnerai"
      :autoStart="false"
    />
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cormorant+Garamond:wght@400;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Inter, system-ui, sans-serif;
  overflow-x: hidden;
}
</style>