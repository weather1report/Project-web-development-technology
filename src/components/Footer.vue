<template>
    <div class="wrapper">
        <div class="container">
            <div class="section">
                <div class="title">
                    О нас
                </div>
                На нашем сайте вы можете с <br>
                помощью удобного поисковика <br>
                найти и купить авиабилеты
            </div>
            <div class="section">
                <div class="title">
                    Контакты
                </div>
                +7 912 345 67 89<br>
                example@mail.ru<br>
            </div>
        </div>
    </div>
</template>

<style scoped>
.wrapper {
    background-color: #404756;
    height: 180px;
    padding-top: 23px;
}

.container {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
}

.section {
    font-size: 20px;
    color: white;
    display: flex;
    flex-direction: column;
    gap: 12px;
}

@media (max-width: 1110px) {
    .wrapper {
        height: 273px;
        padding-top: 19px;
    }
    .container {
        flex-direction: column;
        gap: 26px;
        justify-content: start;
    }

    .section {
        font-size: 16px;
    }
}


</style>