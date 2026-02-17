<script setup>
import IconArrowMoreBIg from '@/components/icons/IconArrowMoreBIg.vue';
import IconArrowMoreSmall from '@/components/icons/IconArrowMoreSmall.vue';
import IconBackArrow from '@/components/icons/IconBackArrow.vue';
import IconCreditCard from '@/components/icons/IconCreditCard.vue';
import IconCross from '@/components/icons/IconCross.vue';
import IconCrossPhone from '@/components/icons/IconCrossPhone.vue';
import IconSberPay from '@/components/icons/IconSberPay.vue';
import IconSBP from '@/components/icons/IconSBP.vue';


</script>

<template>
<div class="container">
    <div class="back-bnt" style="margin-top: 13px;">
        <IconBackArrow></IconBackArrow>
        назад
    </div>
    <dic class="content">
        <div class="title">Оплата <IconCross class="desc"></IconCross><IconCrossPhone class="phone"></IconCrossPhone></div>
        <div class="payments">
            <RouterLink to="/confirm" class="method">
                <IconCreditCard class="icon"></IconCreditCard>
                <div class="name">Банковская карта <div class="description">Сохраненная или новая</div></div>
                <IconArrowMoreBIg class="more-icon desc"></IconArrowMoreBIg>
                <IconArrowMoreSmall class="more-icon phone"></IconArrowMoreSmall>
            </RouterLink>
            <RouterLink to="/confirm" class="method">
                <IconSberPay class="icon"></IconSberPay>
                <div class="name">SberPay<div class="description">Приложение СберБанк Онлайн</div></div>
                <IconArrowMoreBIg class="more-icon desc"></IconArrowMoreBIg>
                <IconArrowMoreSmall class="more-icon phone"></IconArrowMoreSmall>
            </RouterLink>
            <RouterLink to="/confirm" class="method">
                <IconSBP class="icon"></IconSBP>
                <div class="name">СБП<div class="description">Приложение вашего банка</div></div>
                <IconArrowMoreBIg class="more-icon desc"></IconArrowMoreBIg>
                <IconArrowMoreSmall class="more-icon phone"></IconArrowMoreSmall>
            </RouterLink>
        </div>
    </dic>
    
</div>

</template>

<style scoped>

.desc {
    display: flex;
}

.phone {
    display: none;
}

.content {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 820px;
    margin: 17px auto 140px auto;
}

.title {
    width: 100%;
    padding: 17px 0 30px 17px;
    font-size: 32px;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
}

.payments {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 30px;
}

.method {
    width: 100%;
    height: 140px;
    display: flex;
    flex-direction: row;
    padding-left: 16px;
    padding-right: 40px;
    align-items: center;
    border: 1px solid black;
    border-radius: 20px;
}

.method .icon {
    margin-right: 24px;
}

.method .name {
    display: flex;
    flex-direction: column;
    font-size: 28px;
    gap: 6px;
}

.method .name .description {
    font-size: 24px;
    color: #5B5B5B;
}

.method .more-icon {
    margin-left: auto;
}


@media (max-width: 1110px) {
    .desc {
        display: none;
    }

    .phone {
        display: flex;
    }

    .content {
        width: 100%;
        margin: 40px 0 100px 0;
    }

    .title {
        font-size: 20px;
        padding: 0 0 30px 0;
    }

    .method {
        height: 61px;
        padding: 0 21px 0 12px;
    }

    .method .icon {
        width: 35px;
        margin-right: 8px;
    }

    .method .name {
        font-size: 16px;
        gap: 1px;
    }

    .method .name .description {
        font-size: 10px;
    }
}

</style>