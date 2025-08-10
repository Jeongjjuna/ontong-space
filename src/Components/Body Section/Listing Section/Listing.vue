<script setup lang="ts">
import user1 from '/Assets/moon.png'
import user2 from '/Assets/moon.png'
import user3 from '/Assets/moon.png'
import user4 from '/Assets/moon.png'
import {Icon} from "@iconify/vue";
</script>

<template>
  <div class="listingSection">
    <div class="heading flex">
      <h1>My Books</h1>
      <button class="btn flex">
        See All
        <Icon class="icon" icon="pixelarticons:arrow-right"/>
      </button>
    </div>

    <div class="secContainer flex">

      <div class="singleItem flex">
        <!--        <Icon class="icon" icon="pixel:heart-solid" />-->
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791192312880.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9788966263370.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9788966264445.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791140712052.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791140713813.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791158395643.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791192469744.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791169213486.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791162245385.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9791158392758.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9788980783052.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

      <div class="singleItem flex">
        <img src="https://contents.kyobobook.co.kr/sih/fit-in/458x0/pdt/9788997924240.jpg"
             alt="Annual Vince Book Cover"/>
      </div>

    </div>

    <div class="sellers flex">
      <div class="topSellers">
        <div class="heading flex">
          <h3>Top Sellers</h3>
          <button class="btn flex">
            See All
            <Icon class="icon" icon="pixelarticons:arrow-right"/>
          </button>
        </div>

        <div class="card flex">
          <div class="users">
            <img :src="user1" alt="User Image"/>
            <img :src="user2" alt="User Image"/>
            <img :src="user3" alt="User Image"/>
            <img :src="user4" alt="User Image"/>
          </div>
          <div class="cardText">
            <span>
              14.556 Plant sold <br/>
              <small>
                21 Sellers
                <span class="date">7 Days</span>
              </small>
            </span>
          </div>
        </div>
      </div>

      <div class="featuredSellers">
        <div class="heading flex">
          <h3>Featured Sellers</h3>
          <button class="btn flex">
            See All
            <Icon class="icon" icon="pixelarticons:arrow-right"/>
          </button>
        </div>

        <div class="card flex">
          <div class="users">
            <img :src="user3" alt="User Image"/>
            <img :src="user1" alt="User Image"/>
            <img :src="user4" alt="User Image"/>
            <img :src="user2" alt="User Image"/>
          </div>
          <div class="cardText">
            <span>
              28.556 Plant sold <br/>
              <small>
                26 Sellers
                <span class="date">31 Days</span>
              </small>
            </span>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped lang="scss">

.listingSection {
  flex-basis: 70%;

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
    width: 100%;
    margin: 1rem 0;
    gap: 1rem;
    flex-wrap: wrap;
    justify-content: flex-start;

    .singleItem {
      position: relative;
      box-sizing: border-box;
      width: 150px;
      height: 170px;
      padding: 0;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;

      &:hover {
        transform: scale(1.1);
      }

      img {
        width: 100%;
        height: 100%;
        object-fit: contain;
        display: block;
      }

      .icon {
        width: 24px;
        height: 24px;
        position: absolute;
        top: 10px;
        right: 10px;
        color: red;
      }
    }
  }

  .sellers {
    width: 100%;
    justify-content: space-between;
    gap: 1rem;
    align-items: flex-start;

    .topSellers, .featuredSellers {
      .heading {
        padding: 1rem 0;

        .btn {
          padding: .5rem 1rem;
        }
      }

      .card {
        padding: 1rem 1.5rem;
        border-radius: 1rem;
        background: var(--whiteColor);
        gap: 1rem;
        box-shadow: 0 2px 4px var(--inputColor);

        .users {
          padding-right: 1rem;
          border-right: 2px solid var(--greyColor);

          img {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid var(--inputColor);
            transition: .5s ease;

            &:hover {
              transform: translateY(-10px);
            }
          }
        }

        .cardText {
          span {
            color: var(--blackColor);
            font-weight: 500;

            small {
              font-weight: 400;

              .date {
                margin-left: 1rem;
              }
            }
          }
        }
      }
    }
  }
}

@media screen and (max-width: 1560px) {
  .listingSection {
    .secContainer {
      justify-content: center;

      .singleItem {
        width: calc(50% - 1rem);
        height: 280px;
        justify-content: center;
      }
    }

    .sellers {
      flex-direction: column; /* 가로에서 세로로 변경 */
      gap: 2rem; /* 위아래 간격 좀 더 줌 */

      .topSellers,
      .featuredSellers {
        width: 100%; /* 한 줄 꽉 채우기 */
      }
    }
  }
}
</style>