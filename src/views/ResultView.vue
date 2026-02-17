<script setup>
import IconArrow from '@/components/icons/IconArrow.vue';
import IconBackArrow from '@/components/icons/IconBackArrow.vue';
import IconRuble from '@/components/icons/IconRuble.vue';


</script>


<template>
    <div class="phone-head">
        <div class="container">
            <RouterLink to="/" class="back-bnt">
                <IconBackArrow></IconBackArrow>
                назад
            </RouterLink>
            <p>Результаты поиска</p>
        </div>
        <div class="g-line"></div>
        <div class="container"><div class="phone-bar">Сортировка<IconArrow></IconArrow></div></div>
        <div class="g-line"></div>
        <div class="container"><div class="phone-bar">Фильтры<IconArrow></IconArrow></div></div>
        <div class="g-line"></div>
    </div>
    <div class="container">
        
        <div class="sidebar">
            <RouterLink to="/" class="back-bnt">
                <IconBackArrow></IconBackArrow>
                назад
            </RouterLink>
            <div class="sort">
                <p>Сортировка</p>
                <label><input type="radio" name="sort" checked>Рекомендации</label>
                <label><input type="radio" name="sort">Сначала дешевые</label>
                <label><input type="radio" name="sort">Сначала дорогие</label>
                <label><input type="radio" name="sort" checked>Время вылета</label>
                <label><input type="radio" name="sort">Время прибытия</label>
                <label><input type="radio" name="sort">Время в пути</label>
            </div>
            <div class="filters">
                <p>Фильтры</p>
                <div class="filter-list">
                    <div class="filter">Багаж<IconArrow></IconArrow></div>
                    <div class="filter">Пересадки<IconArrow></IconArrow></div>
                    <div class="filter">Авиакомпании<IconArrow></IconArrow></div>
                    <div class="filter">Аэропорт<IconArrow></IconArrow></div>
                    <div class="filter">Время вылета<IconArrow></IconArrow></div>
                    <div class="filter">Время в полете<IconArrow></IconArrow></div>
                    <div class="filter">Модель самолета<IconArrow></IconArrow></div>
                    <div class="filter">Стоимость<IconArrow></IconArrow></div>
                    <div class="filter">Класс комфорта<IconArrow></IconArrow></div>
                </div>
            </div>
        </div>
        <div class="results">
            <p>Результаты поиска</p>
            <div class="card-list">
                <div v-for="value in 3" class="card">
                    <div class="routes">
                        <div class="route">
                            <div class="company">Аэрофлот</div>
                            <div class="route-info">
                                <div class="destination">
                                <div class="time">04:00</div>
                                Кольцово<br>SVX
                            </div>
                            <div class="time-on-board">
                                <div style="width: 40px; height: 1px; margin: 12px 9px; border-top: 1px solid black;"></div>
                                2ч 35м
                                <div class="desc" style="width: 40px; height: 1px; margin: 12px 9px; border-top: 1px solid black;"></div>
                            </div>
                            <div class="destination">
                                <div class="time">6:35</div>
                                Домодедово<br>DME
                                
                            </div>
                            </div>
                        </div>
                        <div class="g-line phone"></div>
                        <div class="route">
                            <div class="company">Аэрофлот</div>
                            <div class="route-info">
                                <div class="destination">
                                <div class="time">18:25</div>
                                Домодедово<br>DME
                                
                            </div>
                            <div class="time-on-board">
                                <div style="width: 40px; height: 1px; margin: 12px 9px; border-top: 1px solid black;"></div>
                                2ч 35м
                                <div class="desc" style="width: 40px; height: 1px; margin: 12px 9px; border-top: 1px solid black;"></div>
                            </div>
                            
                            <div class="destination">
                                <div class="time">22:55</div>
                                Кольцово<br>SVX
                            </div>
                            </div>
                        </div>
                        <div class="g-line phone"></div>
                    </div>
                    <div class="v-line desc"></div>
                    <div class="info-block">
                        <div class="info">Ручная кладь 10кг</div>
                        <div class="info">Багаж 20кг</div>
                        <div class="info" style="display: flex; flex-direction: row; align-items: center;">Тариф <IconArrow></IconArrow></div>   
                        <RouterLink to="/order">10 000 <IconRuble style="color: white;"></IconRuble></RouterLink>
                    </div>
                </div>
            </div>
            
        </div>
    </div>


</template>


<style scoped>



.info-block {
    display: flex;
    flex-direction: column;
    gap: 20px;
    padding: 25px 0 0 25px;
}

.info-block .info {
    font-size: 18px;
}
.info-block a {
    font-size: 24px;
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    width: 180px;
    height: 70px;
    border-radius: 20px;
    background-color: #3561A3;
    color: white;
}

.time-on-board {
    white-space: nowrap;
    font-size: 16px;
    color: #737373;
    margin-top: 2px;
    display: flex;
    flex-direction: row;
}

.destination {
    font-size: 16px;
}

.destination .time {
    font-size: 20px;
}

.results {
    width: 100%;
    padding-top: 22px;
    display: flex;
    flex-direction: column;
}

.card-list {
    padding-top: 27px;
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.card {
    width: 100%;
    height: 250px;
    border: 1px solid black;
    border-radius: 20px;
    display: flex;
    flex-direction: row;
}

.routes {
    width: 555px;
    display: flex;
    flex-direction: column;
    justify-content: space-around;
    align-items: center;
}

.route {
    width: 473px;
    display: flex;
    flex-direction: row;
}

.route .company {
    font-size: 18px;
    margin-right: 47px;
    margin-top: 16px;
}

.route .route-info {
    display: flex;
    flex-direction: row;
}


.container {
    display: flex;
    flex-direction: row;
    gap: 36px;
}

.sidebar  {
    display: flex;
    flex-direction: column;
    width: 300px;
    padding-left: 17px;
    padding-bottom: 52px;
}

.back-bnt {
    margin: 30px 0 17px 40px;
}

.sort {
    padding-top: 10px;
    padding-bottom: 24px;
    display: flex;
    flex-direction: column;
    gap: 22px;
}

p {
    font-size: 32px;
}

.sort label {
    font-size: 20px;
}

.filters {
    margin: 21px 0 36px 0;
}

.filter-list {
    display: flex;
    flex-direction: column;
    gap: 21px;
    margin-top: 27px;
}

.filter-list .filter {
    font-size: 20px;
    width: 236px;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
}

.phone-head {
    display: none;
}

.phone {
    display: none;
}
.desc {
    display: flex;
}

@media (max-width: 1110px) {
    .desc {
        display: none;
    }

    .phone {
        display: flex;
    }
    .back-bnt {
        margin: 0;
    }
    .container {
        display: flex;
        flex-direction: column;
        gap: 0;
    }
    .sidebar {
        display: none;
    }
    .results p {
        display: none;
    }
    .phone-head {
        margin: 10px 0 25px 0;
        display: flex;
        flex-direction: column;
    }
    .phone-head p {
        font-size: 24px;
        margin: 10px 0;
    }
    .phone-bar {
        display: flex;
        flex-direction: row;
        justify-content: space-between;
        width: 100%;
        height: 50px;
        font-size: 20px;
        align-items: center;
    }

    .results {
        margin: 0 0 25px 0;
        padding: 0;
    }

    .card-list {
        padding: 0;
        gap: 20px;
    }

    .card {
        border-radius: 10;
        width: 100%;
        height: 362px;
        display: flex;
        flex-direction: column;
        justify-content: start;
        align-items: start;
        padding: 0;
    }

    .routes {
        width: 100%;
        align-items: start;
        justify-content: start;
    }

    .route {
        margin: 7px;
        display: flex;
        flex-direction: column;
        gap: 10px;
        width: 100%;
    }

    .route .company {
        font-size: 18px;
        margin: 0;
    }

    .route-info .destination {
        font-size: 14px;
    }

    .route-info .destination .time {
        font-size: 16px;
    }
    .time-on-board {
        flex-direction: column;
        margin: 0 10px 0 10px;
    }


    .info-block {
        padding: 5px 0 0 10px;
        gap: 5px;
    }

    .info-block a {
        font-size: 20px;
        height: 60px;
        width: 154px;
        margin: 5px 0 15px 40px;
    }
}

</style>