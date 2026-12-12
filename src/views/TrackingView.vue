<script setup>
import { ref } from 'vue'
const trackingCode = ref('')
const searched = ref(false)
const cleanCode = (value) => value.trim().toUpperCase().replace(/[^A-Z0-9-]/g, '')
function search() { trackingCode.value = cleanCode(trackingCode.value); searched.value = Boolean(trackingCode.value) }
</script>
<template>
    <section class="page-hero">
        <div class="container"><span class="eyebrow eyebrow-light">INFORMACIÓN DE TU ENVÍO</span>
            <h1>Consulta el estado<br><em>de tu mercancía.</em></h1>
            <p>Ingresa el número de guía o referencia entregado al confirmar tu servicio.</p>
        </div>
    </section>
    <section class="section section-soft">
        <div class="container">
            <div class="tracking-card">
                <div class="tracking-symbol"><i class="bi bi-box-seam"></i></div><span
                    class="eyebrow">SEGUIMIENTO</span>
                <h2>¿Dónde está tu envío?</h2>
                <p>Escribe tu número de referencia para consultar el estado disponible.</p>
                <form class="tracking-form" @submit.prevent="search"><label class="visually-hidden"
                        for="trackingCode">Número de guía o referencia</label><input id="trackingCode"
                        v-model="trackingCode" class="form-control" placeholder="Ej. D-00123" required
                        maxlength="40"><button class="btn btn-accent" type="submit">Consultar <i
                            class="bi bi-search ms-2"></i></button></form>
                <div v-if="searched" class="alert alert-warning text-start mt-4" role="status"><strong>Consulta
                        preparada: {{ trackingCode }}</strong>
                    <p class="mb-0 mt-1">El seguimiento en línea requiere conexión con el sistema operativo de la
                        empresa. Aún no hay una API conectada, por lo que no es posible mostrar una ubicación o estado
                        real.</p>
                </div>
                <div class="tracking-help"><i class="bi bi-info-circle"></i><span>¿No tienes tu referencia? <RouterLink
                            to="/contacto">Comunícate con nuestro equipo.</RouterLink></span></div>
            </div>
        </div>
    </section>
</template>
