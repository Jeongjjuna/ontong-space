<script setup lang="ts">
import logo from '/Assets/moon.png'
import {Icon} from "@iconify/vue";
</script>

<template>
  <div class="sideBar grid">
    <div class="logoDiv flex">
      <img :src="logo" alt="Image Name"/>
      <h2>Ontong Space</h2>
    </div>

    <div class="menuDiv">
      <h3 class="divTitle">
        QUICK MENU
      </h3>
      <ul class="menuLists grid">
        <li class="listItem">
          <a href="#" class="menuLink flex">
<!--            <Icon icon="mdi-light:home" style="font-size: 48px; color: red"></Icon>-->
            <Icon icon="pixelarticons:clock" width="24" height="24" />
            <span class="smallText">
              Dash board
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <!--            <Icon icon="mdi-light:home" style="font-size: 48px; color: red"></Icon>-->
            <Icon icon="pixelarticons:downasaur" width="24" height="24" />
            <span class="smallText">
              My Orders
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <!--            <Icon icon="mdi-light:home" style="font-size: 48px; color: red"></Icon>-->
            <Icon icon="pixelarticons:moon-star" width="24" height="24" />
            <span class="smallText">
              Explore
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <!--            <Icon icon="mdi-light:home" style="font-size: 48px; color: red"></Icon>-->
            <Icon icon="pixelarticons:heart" width="24" height="24" />
            <span class="smallText">
              Products
            </span>
          </a>
        </li>
      </ul>
    </div>

    <div class="settingsDiv">
      <h3 class="divTitle">
        SETTINGS
      </h3>
      <ul class="menuLists grid">
        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon icon="pixelarticons:mood-happy" width="24" height="24" />
            <span class="smallText">
              Charts
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <!--            <Icon icon="mdi-light:home" style="font-size: 48px; color: red"></Icon>-->
            <Icon icon="pixelarticons:zap" width="24" height="24" />
            <span class="smallText">
              Trends
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon icon="pixelarticons:sun-alt" width="24" height="24" />
            <span class="smallText">
              Contact
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon icon="pixelarticons:music" width="24" height="24" />
            <span class="smallText">
              Billing
            </span>
          </a>
        </li>
      </ul>
    </div>

    <div class="sideBarCard">
      <Icon icon="quill:info" width="32" height="32" />
      <div class="cardContent">
        <div class="circle1"></div>
        <div class="circle1"></div>

        <h3>Help Center</h3>
        <p>Having trouble in Ontong Space, please contact us from for more questions.</p>
        <button class="btn">Go to help center</button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.sideBar{
  background: var(--whiteColor);
  box-shadow: 1px 0 4px var(--greyText);
  max-width: 18%;
  height: 100%;
  gap: 3rem;
  overflow: auto;

  .logoDiv{
    padding: 1rem 1rem 0;
    cursor: pointer;

    img{
      background: var(--whiteColor);
      max-width: 100px;
      margin-right: .1rem;
      border-radius: 2px;
      padding: .2px;
    }

    h2{
      font-size: var(--h1FontSize);
      color: var(--PrimaryColor);
    }
  }

  .menuDiv, .settingsDiv {
    .divTitle{
      font-size: var(--h3FontSize);
      color: var(--blackColor);
      padding: 0 1.5rem 1.5rem;
    }

    .menuLists{
      .listItem{
        padding: .2rem 1.5rem;
        width: 100%;
        position: relative;

        &::before{
          position: absolute;
          content: '';
          height: 100%;
          left: 0;
          width: 5px;
          bottom: 0;
          border-top-right-radius: 10px;
          border-bottom-right-radius: 10px;
          background: var(--PrimaryColor);
        }

        .menuLink{
          color: var(--greyText);
          font-weight: 500;
          .icon {
            margin-right: 5rem;
          }
        }

        &:hover .menuLink{
          color: var(--PrimaryColor);
          transition: 0;
        }

        &:hover::before{
          height: 100%;
          transition: .3s ease;
        }
      }
    }
  }

  .sideBarCard{
    width: 100%;
    padding: 1rem;
    text-align: center;
    position: relative;

    .icon{
      position: absolute;
      background: var(--HoverColor);
      border: 10px solid var(--whiteColor);
      font-size: 3rem;
      border-radius: 50%;
      top: -8px;
      right: 50%;
      transform: translate(50%);
      z-index: 100;
    }

    .cardContent{
      position: relative;
      padding: 1rem;
      background: var(--HoverColor);
      border-radius: 10px;
      overflow: hidden;

      h3{
        font-size: var(--h3FontSize);
        margin-top: 1rem;
        padding: 1rem 0;
        font-weight: 800;
        color: var(--blackColor);
      }

      p{
        font-size: var(--normalFontSize);
        color: var(--textColor);
        padding-bottom: 1rem;
        font-weight: 500;
      }

      .btn{
        position: relative;
        color: var(--textColor);
        z-index: 10000;
      }

      .circle1, .circle2{
        position: absolute;
        background: var(--paleGreen);
        border-radius: 50%;
        opacity: .7;
      }

      .circle1{
        height: 100px;
        width: 100px;
        top: -50px;
        left: -50px;
      }

      .circle2{
        height: 150px;
        width: 150px;
        bottom: -80px;
        right: -70px;
        z-index: 1;
      }
    }
  }
}
</style>