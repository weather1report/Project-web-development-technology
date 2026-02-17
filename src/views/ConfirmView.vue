<script setup>
import IconDownload from '@/components/icons/IconDownload.vue';
import IconDownloadSmall from '@/components/icons/IconDownloadSmall.vue';
import IconMasterCard from '@/components/icons/IconMasterCard.vue';
import IconRuble from '@/components/icons/IconRuble.vue';



</script>



<template>

<div class="container">
    <div class="main-title">Операция прошла успешно!</div>

    <div class="tickets">
        Билеты
        <div class="desc">
            <a href="/" class="pdf">tickets.pdf</a>
            <a href="/" class="download"><IconDownload></IconDownload></a>
        </div>
        <a href="/" class="phone phone-download">tickets.pdf <IconDownloadSmall></IconDownloadSmall></a>
    </div>
</div>

<div class="phone" style="width: 100%;">
<div class="container">
    <div class="phone-title">Информация о рейсе</div>
</div>
<div class="g-line"></div>
</div>
<div class="container">
    <div class="title desc" style="margin-bottom: 20px;">Информация о рейсе</div>

    <div class="card">
        <div class="card-title">Екатеринбург <IconArrowFromTo class="desc"></IconArrowFromTo><IconFromToPhone class="phone"></IconFromToPhone> Москва</div>
        <div class="info">
            <div class="section">
                <p>Аэропорт</p>
                <div class="section-info desc" style="flex-wrap: wrap; width: 240px; height: 152px; row-gap: 50px;">
                    <div>04:00<br>23 янв.</div>
                    <div>Кольцово<br>SVX</div>
                    <div>06:35<br>23 янв.</div>
                    <div>Домодедово<br>DME</div>
                </div>
                <div class="section-info phone" style="flex-wrap: wrap; width: 256px; row-gap: 30px;">
                    <div>04:00<br>23 янв.</div>
                    <div>Кольцово<br>SVX</div>
                    <div>06:35<br>23 янв.</div>
                    <div>Домодедово<br>DME</div>
                </div>
            </div>
            <div class="section">
                <p>Рейс</p>
                <div class="section-info">
                    DP-6542<br>
                    Pobeda<br>
                    Boeing 737-800<br>
                </div>
                <p style="margin-top: 17px;">В пути</p>
                <div class="section-info">
                    2ч 35 минут
                </div>
            </div>
            <div class="section">
                <p>Тарифы</p>
                <div class="section-info tariff">
                    <div>Эконом <div style="font-size: 13px; color: #868686; margin-top: 7px;">Ручная кладь 36Х30Х27<br>Сдаваемый багаж платно<br>Возврат нет<br>Обмен нет</div></div>
                    <div>Эконом максимум<div style="font-size: 13px; color: #868686; margin-top: 7px;">Ручная кладь 36Х30Х27 см<br>Сдаваемый багаж 20 кг Х 1 место<br>Возврат Да<br>Обмен Да за 48 ч до вылета</div></div>
                </div>
            </div>
        </div>
    </div>
</div>

<div class="phone" style="width: 100%;">
<div class="container">
    <div class="phone-title" style="margin-top: 20px;">Оплата</div>
</div>
<div class="g-line"></div>
</div>
<div class="container">
    <div class="title desc" style="margin-bottom: 20px;margin-top: 32px;">Оплата</div>
    <div class="card" style="margin-bottom: 70px;">
        <div class="card-title">Банковская карта</div>
        <div class="payment">
            <div class="master-card">
                <IconMasterCard></IconMasterCard>
                1234 5678 ** **
            </div>
            
            <div class="price">10 000<IconRuble></IconRuble></div>
        </div>
    </div>
</div>




</template>




<style scoped>

.master-card {
    display: flex;
    flex-direction: row;
    gap: 22px;
    font-size: 16px;
}

.desc {
    display: flex;
}

.phone {
    display: none;
}

.payment {
    display: flex;
    flex-direction: row;
    justify-content: start;
    gap: 22px;
    align-items: start;
    
}

.payment .price {
    margin-left: auto;
    font-size: 40px;
    display: flex;
    flex-direction: row;
    align-items: center;
}

.main-title {
    font-size: 36px;
    margin: 26px 0 34px 0;
}

.tickets {
    font-size: 36px;
    display: flex;
    flex-direction: row;
    align-items: center;
    margin-bottom: 40px;
}

.tickets .pdf {
    width: 217px;
    height: 70px;
    border: 1px solid black;
    border-radius: 20px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 24px;
    margin: 0 13px 0 55px;
}

.tickets .download {
    display: flex;
    justify-content: center;
    align-items: center;
    border: 1px solid black;
    border-radius: 20px;
    width: 70px;
    height: 70px;
}

.card .info {
    display: flex;
    flex-direction: row;
    gap: 77px;
}

.container .title {
    font-size: 32px;
    margin-left: 35px;
}


.card {
    padding: 24px 35px 35px 35px;
    border: 1px solid black;
    border-radius: 20px;
}

.card .card-title {
    font-size: 28px;
    display: flex;
    flex-direction: row;
    gap: 18px;
    align-items: center;
    margin-bottom: 45px;
}

.section p {
    font-size: 20px;
    color: #747474;
    margin-bottom: 20px;
}

.section {
    display: flex;
    flex-direction: column;
}

.section-info {
    font-size: 20px;
    display: flex;
    flex-direction: row;
    justify-content: start;
    gap: 40px;
    align-items: space-between;
}



@media (max-width: 1110px) {
    .desc {
        display: none;
    }
    .phone {
        display: flex;
        flex-direction: column;
        overflow: hidden;
        max-width: 100%;
    }

    .main-title {
        margin: 10px 0 33px 0;
        font-size: 24px;
        width: 220px;
    }

    .tickets {
        font-size: 20px;
        justify-content: space-between;
    }

    .phone-download {
        width: 160px;
        height: 40px;
        display: flex;
        flex-direction: row;
        justify-content: center;
        align-items: center;
        gap: 7px;
        border: 1px solid black;
        border-radius: 20px;
        font-size: 16px;
    }

    .phone-title {
        display: flex;
        flex-direction: column;
        margin: 0 0 5px 0;
        font-size: 24px;
    }

    .card {
        padding: 0;
        margin-top: 20px 0 30px 0;
        border: none;
    }

    .card .card-title {
        font-size: 20px;
        width: 100%;
        margin-bottom: 25px;
        gap: 10px;
        margin-top: 20px;
    }

    .section p {
        font-size: 16px;
        margin-bottom: 15px;
    }

    .section-info {
        font-size: 16px;
        gap: 50px;
        flex-direction: row;
    }

    .card .info {
        gap: 30px;
        flex-direction: column;
    }
    .tariff {
        display: flex;
        flex-direction: column;
        gap: 15px;
    }
    .master-card {
        gap: 16px;
    }

    .payment {
        flex-direction: column;
        gap: 0;
    }

    .payment .price {
        font-size: 30px;
    }
}


</style>