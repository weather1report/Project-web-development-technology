<script setup>
import IconArrow from '@/components/icons/IconArrow.vue';
import IconPeople from '@/components/icons/IconPeople.vue';
import IconRuble from '@/components/icons/IconRuble.vue';
import IconSearch from '@/components/icons/IconSearch.vue';
import IconSwap from '@/components/icons/IconSwap.vue';

</script>


<template>
    <div class="container phone-wrapper">
        <p>Поиск авиабилетов</p>
        <div class="block">
            <input type="text" placeholder="Откуда">
        </div>
        <div class="block">
            <input type="text" placeholder="Куда">
        </div>
        <div class="block">
            <div class="date-wrapper">
            <input type="date" class="date-input" required>
            <span class="placeholder">Туда</span>
            </div>
        </div>
        
        <div class="block">
            <div class="date-wrapper">
            <input type="date" class="date-input" required>
            <span class="placeholder">Обратно</span>
        </div>
        </div>

        <div class="block">
            1 пассажир <IconArrow></IconArrow>
        </div>
        
        <RouterLink to="/result" class="search--bnt">
            Поиск <IconSearch></IconSearch>
        </RouterLink>
    </div>
    <div class="wrapper">
        <div class="container search">
            <p>Поиск авиабилетов</p>
            <div class="searchline">
                <input type="text" placeholder="Откуда">
                <div class="v-line" ></div>
                <IconSwap style="margin: 0 17px;"></IconSwap>
                <div class="v-line" ></div>
                <input type="text" placeholder="Куда">
                <div class="v-line" ></div>
                <div class="date-wrapper">
                    <input type="date" class="date-input" required>
                    <span class="placeholder">Туда</span>
                </div>
                <div class="v-line" ></div>
                <div class="date-wrapper">
                    <input type="date" class="date-input" required>
                    <span class="placeholder">Обратно</span>
                </div>
                <div class="v-line"></div>
                <div class="people">
                    <IconPeople style="margin-right: 10px;"></IconPeople>
                    1
                    <IconArrow></IconArrow>
                </div>
                <div class="v-line"></div>
                <RouterLink to="/result" class="search--bnt">
                    Поиск
                </RouterLink>
            </div>
        </div>
    </div>

    <div class="container popular">
        <p>Популярне направления</p>
        <RouterLink href="/">
            Екатеринбург - Москва
            <div class="price">от 4000 <IconRuble></IconRuble> </div>
        </RouterLink>
        <RouterLink href="/">
            Москва - Санкт-Петербург
            <div class="price">от 4000 <IconRuble></IconRuble> </div>
        </RouterLink>
        <RouterLink href="/">
            Владивосток - Москва
            <div class="price">от 4000 <IconRuble></IconRuble> </div>
        </RouterLink>
        <RouterLink href="/">
            Казань - Екатеринбург
            <div class="price">от 4000 <IconRuble></IconRuble> </div>
        </RouterLink>
    </div>

</template>


<style scoped>

.phone-wrapper {
    display: none;
}



.popular {
    padding-top: 30px;
    padding-bottom: 70px;
}

.popular p {
    font-size: 32px;
    color: black;
    margin-bottom: 44px;
}

.popular a {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    margin-bottom: 28px;
    width: 500px;
    font-size: 24px;
    color: #354DC8;
}

.popular a .price {
    color: black;
    margin-left: 54px;
}



.search--bnt {
    height: 100%;
    width: 136px;
    background-color: #3561A3;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
    font-size: 24px;
    border-radius: 0 10px 10px 0;
}

.people {
    padding: 0 17px;
    width: 104px;
    display: flex;
    flex-direction: row;
    align-items: center;
}

.date-wrapper {
  position: relative;
  display: inline-block;
}

.date-input {

  margin: 0 17px;
  width: 139px;
}

.date-input::-webkit-calendar-picker-indicator {
  opacity: 1;
  cursor: pointer;
  width: 20px;
  height: 20px;
}


.date-input:invalid {
  color: transparent;
}


.date-input:invalid + .placeholder {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: black;

  pointer-events: none;
}


.date-input:valid + .placeholder {
  display: none;
}


.date-input:valid {
  color: #000;
  font-size: 20px;
}

.wrapper {
    height: 600px;
    background-image: url('backgroundHome.png');
    background-position: center;
    background-repeat: no-repeat;
    background-size: cover;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.search {
    font-size: 20px;
    background-color: white;
    height: 200px;
    border-radius: 20px;
    padding-top: 23px;
    padding-left: 55px;
    padding-right: 55px;
    display: flex;
    flex-direction: column;
    gap: 29px;
}

.search p {
    font-size: 32px;
}

.searchline {
    align-items: center;
    display: flex;
    flex-direction: row;
    height: 70px;
    gap: 0px;
    border: 1px solid black;
    border-radius: 10px;
}

.searchline input[type="text"] {
    font-size: 20px;
    color: black;
    border: none;
    margin: 0 17px;
    max-width: 136px;
}

@media (max-width: 1110px) {
    .wrapper {
        display: none;
    }
    .phone-wrapper {
        display: flex;
        flex-direction: column;
        gap: 22px;
    }

    .phone-wrapper input {
        font-size: 20px;
        max-width: 222px;
    }

    .phone-wrapper .block {
        display: flex;
        justify-content: center;
        align-items: center;
        font-size: 20px;
        width: 100%;
        height: 70px;
        border: 1px solid black;
        border-radius: 10px;
    }

    .phone-wrapper p {
        margin-top: 30px;
        font-size: 24px;
    }

    .phone-wrapper a {
        height: 70px;
        background-color: #3561A3;
        width: 100%;
        border-radius: 10px;
        gap: 6px;
    }

    .popular {
        padding-top: 50px;
    }

    .popular p {
        margin-bottom: 34px;
    }

    .popular a {
        font-size: 20px;
        flex-direction: column;
        align-items: start;
        margin-bottom: 6px;
        width: 100%;
    }

    .popular a .price {
        margin: 0;
    }


}


</style>