<script setup>
import IconArrow from '@/components/icons/IconArrow.vue';
import IconArrowFromTo from '@/components/icons/IconArrowFromTo.vue';
import IconBackArrow from '@/components/icons/IconBackArrow.vue';
import IconCross from '@/components/icons/IconCross.vue';
import IconPlus from '@/components/icons/IconPlus.vue';
import IconRuble from '@/components/icons/IconRuble.vue';
import IconFromToPhone from '@/components/icons/IconFromToPhone.vue';

</script>


<template>
<div class="container">
    <RouterLink to="/result" class="back-bnt phone" style="margin: 10px 0; flex-direction: row;"><IconBackArrow></IconBackArrow>назад</RouterLink>
</div>

<div class="phone" style="width: 100%;">
    <div class="container">
        <div class="phone-title ">Информация о рейсе</div>
    </div>
    <div class="g-line"></div>
</div>
<div class="container">
    <RouterLink to="/result" class="back-bnt desc" style="margin: 15px 0;"><IconBackArrow></IconBackArrow>назад</RouterLink>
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

<div class="phone" style="margin-top: 30px;">
    <div class="container">
        <div class=" phone-title">Пассажиры</div>
    </div>
    <div class="g-line"></div>
</div>


<div class="container">
    <div class="title desc" style="margin-top: 24px; margin-bottom: 24px;">Пассажиры</div>
    <div class="card">
        <div style="display: flex; flex-direction: row; align-items: start; justify-content: space-between; width: 100%;">
        <div class="card-title">
            Пассажир 1
        </div>
        <a class="clear-fields"><div class="desc">Отчистить поля </div><IconCross style="height: 45px;"></IconCross></a>
        </div>

        <div class="inputs">
            <div style="position: relative;">
                <input type="text" placeholder="IVANOV">
                <label>Фамилия</label>
            </div>
            <div style="position: relative;">
                <input type="text" placeholder="IVAN">
                <label>Имя</label>
            </div>
            <div style="position: relative;">
                <input type="text" placeholder="IVANOVICH">
                <label>Отчество</label>
            </div>
            <div style="position: relative;">
                <input type="date">
                <label>Дата рождения</label>
            </div>
            <div style="position: relative;">
                <input type="text" placeholder="RUSSIA">
                <label>Гражданство</label>
            </div>
            <div style="position: relative;">
                <input type="text" placeholder="**** ******">
                <label>Серия и номер документа</label>
            </div>
        </div>

        <div class="rate">
        Тариф:
        <div class="choice">
            Эконом <IconArrow></IconArrow>
        </div>
        </div>
    </div>

    <button class="add-passanger">
        Добавить пассажира <IconPlus class="icon"></IconPlus>
    </button>

    <div class="end-info">
        <div class="total">
            Итого:
            <div class="v-line"></div>
            <div style="display: flex;flex-direction: row;align-items: center;">10 000<IconRuble></IconRuble></div>
        </div>

        <RouterLink to="/payment">Перейти к оплате</RouterLink>
    </div>

    

</div>

</template>

<style scoped>

.clear-fields {
    display: flex; flex-direction: row; align-items: center;font-size: 15px;color: #767676;
}

.end-info {
    display: flex;
    flex-direction: row;
    gap: 100px;
    align-items: center;
    margin-bottom: 40px;
}

.end-info a {
    border-radius: 20px;
    background-color: #3561A3;
    color: white;
    width: 278px;
    height: 70px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 24px;
}

.total {
    font-size: 24px;
    display: flex;
    flex-direction: row;
    align-items: center;
    justify-content: space-around;
    width: 260px;
    height: 70px;
    border: 1px solid black;
}


.add-passanger {
    margin: 30px 0 30px 0;
    width: 350px;
    height: 70px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 24px;
    border: 1px solid black;
    border-radius: 0;
    background-color: white;
}

.add-passanger:active {
    background-color: whitesmoke;
}

.add-passanger:active .icon {
    color: whitesmoke;
}

.rate {
    margin-top: 30px;
    font-size: 20px;
    display: flex;
    flex-direction: row;
    gap: 30px;
    align-items: center;
    color: #747474;
}

.rate .choice {
    font-size: 24px;
    color: black;
}

.inputs {
    display: flex;
    flex-direction: row;
    width: 815px;
    gap: 30px;
    flex-wrap: wrap;
}

input {
  padding-top: 27px;
  padding-left: 20px;
}

label {
  position: absolute;
  top: 6px;
  left: 20px;
  font-size: 16px;
  color: #767676;
  pointer-events: none;
}


input {
    width: 250px;
    height: 66px;
    font-size: 24px;
    border: 1px solid #767676;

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

.desc {
    display: flex;
}

.phone {
    display: none;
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
    .clear-fields {
        margin-top: 10px;
    }
    .inputs {
        width: 100%;
    }
    .inputs input {
        width: 256px;
    }

    .add-passanger {
        width: 100%;
        font-size: 16px;
    }
    .rate {
        font-size: 16px;
    }
    .rate .choice {
        font-size: 20px;
    }
    .add-passanger .icon {
        scale: 0.7; 
    }
    .end-info {
        flex-direction: column;
        width: 100%;
        gap: 40px;
    }
}

</style>