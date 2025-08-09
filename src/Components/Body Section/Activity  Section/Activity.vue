<script setup lang="ts">
import moon from '/Assets/moon.png'
import {Icon} from "@iconify/vue";
</script>

<template>
  <div class="activitySection">
    <div class="heading flex">
      <h1>Resent Activity</h1>
      <button class="btn flex">
        See All
        <Icon class="icon" icon="pixelarticons:arrow-right"/>
      </button>
    </div>

    <div class="secContainer grid">

      <div class="singleCustomer flex">
        <img :src="moon" alt="Customer Image">
        <div class="customerDetails">
          <span class="name">Ola Martha</span>
          <small>Ordered a new plant</small>
        </div>
        <div class="duration">
          2 min ago
        </div>
      </div>

      <div class="singleCustomer flex">
        <img :src="moon" alt="Customer Image">
        <div class="customerDetails">
          <span class="name">Ola Martha</span>
          <small>Ordered a new plant</small>
        </div>
        <div class="duration">
          2 min ago
        </div>
      </div>

      <div class="singleCustomer flex">
        <img :src="moon" alt="Customer Image">
        <div class="customerDetails">
          <span class="name">Ola Martha</span>
          <small>Ordered a new plant</small>
        </div>
        <div class="duration">
          2 min ago
        </div>
      </div>

      <div class="singleCustomer flex">
        <img :src="moon" alt="Customer Image">
        <div class="customerDetails">
          <span class="name">Ola Martha</span>
          <small>Ordered a new plant</small>
        </div>
        <div class="duration">
          2 min ago
        </div>
      </div>

      <div class="singleCustomer flex">
        <img :src="moon" alt="Customer Image">
        <div class="customerDetails">
          <span class="name">Ola Martha</span>
          <small>Ordered a new plant</small>
        </div>
        <div class="duration">
          2 min ago
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped lang="scss">
.activitySection {
  flex-basis: 50%;

  .heading {
    width: 100%;
    justify-content: space-between;

    h1 {
      font-size: var(--h2FontSize);
      color: var(--blackColor);
      font-weight: 700;
    }

    .btn {
      white-space: nowrap;
      border: 1px solid transparent;
    }

    .btn:hover {
      border: 1px solid var(--primaryColor);
    }
  }

  .secContainer {
    margin-top: 1rem;

    .singleCustomer {
      align-items: flex-start;
      justify-content: space-between;

      img {
        width: 40px;
        height: 40px;
        object-fit: cover;
        border-radius: 50%;
        box-shadow: 0 2px 4px var(--itemCardColor);
        margin-right: 1rem;
      }

      .customerDetails {
        flex: 1;

        .name {
          font-size: var(--h3FontSize);
          font-weight: 600;
          color: var(--blackColor);
          display: block;
        }

        small {
          font-weight: 500;
          color: var(--textColor);
          font-size: var(--smallFontSize);
        }
      }

      .duration {
        color: var(--textColor);
        font-weight: 500;
        font-size: var(--smallFontSize);
      }
    }
  }
}

@media screen and (max-width: 1300px) {
  .activitySection {
    .heading {
      margin-right: 2rem;
    }
  }
}
</style>