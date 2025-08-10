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
        Profile
      </h3>
      <ul class="menuLists grid">
        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon class="icon" icon="pixelarticons:clock"/>
            <span class="smallText">
              About Me
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon class="icon" icon="pixelarticons:downasaur"/>
            <span class="smallText">
              Tech Stack
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon class="icon" icon="pixelarticons:moon-star"/>
            <span class="smallText">
              Github
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon class="icon" icon="pixelarticons:heart"/>
            <span class="smallText">
              LinkedIn
            </span>
          </a>
        </li>
      </ul>
    </div>

    <div class="settingsDiv">
      <h3 class="divTitle">
        MySpace
      </h3>
      <ul class="menuLists grid">
        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon class="icon" icon="pixelarticons:mood-happy"/>
            <span class="smallText">
              Charts
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <!--            <Icon icon="mdi-light:home" style="font-size: 48px; color: red"></Icon>-->
            <Icon class="icon" icon="pixelarticons:zap"/>
            <span class="smallText">
              Story
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon class="icon" icon="pixelarticons:sun-alt"/>
            <span class="smallText">
              Book
            </span>
          </a>
        </li>

        <li class="listItem">
          <a href="#" class="menuLink flex">
            <Icon class="icon" icon="pixelarticons:music"/>
            <span class="smallText">
              Blog
            </span>
          </a>
        </li>
      </ul>
    </div>

    <div class="sideBarCard">
      <Icon class="icon" icon="pixelarticons:code"/>
      <div class="cardContent">
        <div class="circle1"></div>
        <div class="circle1"></div>

        <h3>내 작은 공간, 어때요?</h3>
        <p>불편한 점 있으면 알려 주세요.
          우리 함께 코딩하며 더 좋은 세상을 그려나가요.</p>
        <button class="btn">Code With me</button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.sideBar {
  background: var(--whiteColor);
  box-shadow: 1px 0 4px var(--greyText);
  max-width: 18%;
  min-width: 150px;
  height: 100%;
  gap: 3rem;
  overflow: auto;

  .logoDiv {
    padding: 1rem 1rem 0;
    cursor: pointer;

    img {
      background: var(--whiteColor);
      max-width: 100px;
      margin-right: .1rem;
      border-radius: 2px;
      padding: .2px;
    }

    h2 {
      font-size: var(--h1FontSize);
      color: var(--primaryColor);
    }
  }

  .menuDiv, .settingsDiv {
    .divTitle {
      font-size: var(--h3FontSize);
      color: var(--blackColor);
      padding: 0 1.5rem 1.5rem;
    }

    .menuLists {
      .listItem {
        padding: .2rem 1.5rem;
        width: 100%;
        position: relative;

        &::before {
          position: absolute;
          content: '';
          height: 0;
          left: 0;
          width: 5px;
          bottom: 0;
          border-top-right-radius: 10px;
          border-bottom-right-radius: 10px;
          background: var(--primaryColor);
        }

        .menuLink {
          color: var(--greyText);
          font-weight: 500;
          transition: 0s;

          .icon {
            margin-right: .5rem;
            width: 24px;
            height: 100%;
          }
        }

        &:hover .menuLink {
          color: var(--primaryColor);
          transition: 0s;
        }

        &:hover::before {
          height: 100%;
          transition: .3s ease;
        }
      }
    }
  }

  .sideBarCard {
    width: 100%;
    padding: 1rem;
    text-align: center;
    position: relative;

    .icon {
      position: absolute;
      background: var(--whiteColor);
      border: 10px solid var(--whiteColor);
      font-size: 3rem;
      border-radius: 50%;
      top: -8px;
      right: 50%;
      transform: translate(50%);
      z-index: 100;
    }

    .cardContent {
      position: relative;
      padding: 1rem;
      background: var(--hoverColor);
      border-radius: 10px;
      overflow: hidden;

      h3 {
        font-size: var(--h3FontSize);
        margin-top: 1rem;
        padding: 1rem 0;
        font-weight: 800;
        color: var(--blackColor);
      }

      p {
        font-size: var(--normalFontSize);
        color: var(--textColor);
        padding-bottom: 1rem;
        font-weight: 500;
      }

      .btn {
        position: relative;
        color: var(--textColor);
        z-index: 10000;
      }

      .circle1, .circle2 {
        position: absolute;
        background: var(--paleGreen);
        border-radius: 50%;
        opacity: .7;
      }

      .circle1 {
        height: 100px;
        width: 100px;
        top: -50px;
        left: -50px;
      }

      .circle2 {
        height: 150px;
        width: 150px;
        bottom: -80px;
        right: -70px;
        z-index: 1;
      }
    }
  }
}

@media screen and (max-width: 1660px) {
  .sideBar{
    min-width: 12%;

    .logoDiv{
      flex-direction: column;

      h2{
        margin-top: 24px;
        font-size: var(--h3FontSize);
      }
    }

    .sideBarCard {
      display: none;
    }
  }
}

@media screen and (max-width: 745px) {
  .sideBar {
    min-width: 54px;

    .logoDiv{
      text-align: center;
      margin: auto;
      padding: 1.5rem .5rem 0;

      .img{
        max-width: 50px;
        margin: 0;
        border-radius: 10px;
        padding: .5rem;
      }
      h2{
        display: none;
      }
    }

    .divTitle, .smallText{
      display: none;
    }

    .menuDiv, .settingsDiv {
      .menuLists{
        .listItem{
          padding: .2rem .5rem;

          .menuLink{
            justify-content: center;
            .icon {
              margin: 0;
              width: 28px;
              height: auto;
            }
          }
        }
      }
    }
  }
}
</style>