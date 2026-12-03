<template>
    <div class="box">
        <h3 class="title is-5">App native pour votre smartphone</h3>
        <p>
            Téléchargez l'application Coworking Metz Le Poulailler pour gérer votre compte et vos
            accès
            à l'espace depuis votre smartphone
        </p>

        <div class="liens-app">
            <a target="_blank"
                href='https://play.google.com/store/apps/details?id=fr.coworking_metz.mobile&hl=fr&pcampaignid=pcampaignidMKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1'><img
                    alt='Disponible sur Google Play' style="aspect-ratio: 27/9;"
                    src='https://play.google.com/intl/en_us/badges/static/images/badges/fr_badge_web_generic.png' /></a>

            <a target="_blank" href="https://apple.co/3KPm25g"><img
                    style="aspect-ratio: 30/9;object-fit: contain;"
                    src="https://developer.apple.com/app-store/marketing/guidelines/images/badge-example-preferred_2x.png"></a>
        </div>
        <p class="lien-apk">
            <a :href="apkUrl" target="_blank" rel="noopener" download>Télécharger l'APK Android</a>
        </p>
    </div>
</template>

<script setup>
const apkUrl = `https://tools.coworking-metz.fr/app/app-coworking-metz.apk?${Date.now()}`;
</script>

<style>
.liens-app {
    display: flex;
    gap: 1em;
    margin-block: 1em;
    flex-wrap: wrap;
}

.liens-app a {
    flex: 1;
    min-width: 200px;
    display: flex;
    align-items: center;
    justify-content: center;

}

.liens-app img {
    width: 100%;
    object-fit: cover;
}

.lien-apk {
    text-align: center;
    font-size: 0.85em;
    margin-top: -0.5em;
}

.lien-apk a {
    text-decoration: underline;
    opacity: 0.7;
}
</style>
