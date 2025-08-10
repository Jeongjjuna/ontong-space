<script setup lang="ts">
import profile from '/Assets/profile.png'
import inosuke from '/Assets/inosuke.png'
import muichiro from '/Assets/muichiro.png'
import video from '/Assets/video.mp4'
import {Icon} from "@iconify/vue";
import {onBeforeUnmount, onMounted, ref} from "vue";

const currentDate = ref('')
const currentTime = ref('')
const utcOffset = ref('')

function updateTime() {
  const now = new Date()
  const year = now.getFullYear()
  const month = (now.getMonth() + 1).toString().padStart(2, '0')
  const day = now.getDate().toString().padStart(2, '0')
  const hours = now.getHours().toString().padStart(2, '0')
  const minutes = now.getMinutes().toString().padStart(2, '0')
  const seconds = now.getSeconds().toString().padStart(2, '0')

  currentDate.value = `${year}.${month}.${day}`
  // currentTime.value = `${hours}:${minutes}:${seconds}`
  currentTime.value = `${hours}:${minutes}`


  // UTC Offset 계산 (분 단위 → 시간 단위)
  const offsetMinutes = now.getTimezoneOffset()
  const offsetHours = -offsetMinutes / 60
  const sign = offsetHours >= 0 ? '+' : '-'
  utcOffset.value = `UTC${sign}${Math.abs(offsetHours)}`
}

let timerInterval: number

onMounted(() => {
  updateTime()
  timerInterval = window.setInterval(updateTime, 1000)
})

onBeforeUnmount(() => {
  clearInterval(timerInterval)
})

const allIcons = [
  "devicon:kotlin", "devicon:java", "devicon:spring", "devicon:junit",
  "devicon:gradle", "devicon:mysql", "devicon:redis", "devicon:docker",
  "devicon:kubernetes", "devicon:nats", "devicon:python", "devicon:linux",
  "devicon:amazonwebservices-wordmark", "devicon:git", "devicon:github",
  "devicon:githubactions", "devicon:vuejs", "devicon:react", "devicon:vitejs"
]

const visibleIcons = allIcons.slice(0, 7) // 처음 5개만 보여줌
const showAll = ref(false)

</script>

<template>
  <div class="topSection">
    <div class="headerSection flex">
      <div class="title">
        <h1>Ontong Space 에 어서 오세요</h1>
        <p>코드 한 줄 한 줄, 오늘도 함께 써 내려가 볼까요?</p>
      </div>

      <div class="searchBar flex">
        <input type="text" placeholder="Search Dashboard">
        <Icon class="icon" icon="pixelarticons:search" width="24" height="24"/>
      </div>

      <div class="timer flex">
        <span class="date">
          <Icon class="icon" icon="material-symbols:calendar-month-rounded"/>
          {{ currentDate }}</span>
        <span class="divider">|</span>
        <span class="time">
          <Icon class="icon" icon="material-symbols:nest-clock-farsight-analog-outline-rounded"/>
          {{ currentTime }}
        </span>
        <span class="utc">( {{ utcOffset }} )</span>
      </div>

      <div class="adminDiv flex">
        <Icon class="icon" icon="pixelarticons:message-processing"/>
        <Icon class="icon" icon="pixelarticons:notification"/>
        <div class="adminImage">
          <img :src="profile" alt="Profile Image"/>
        </div>
      </div>
    </div>

    <div class="cardSection flex">
      <div class="rightCard flex">
        <h1>코딩으로 그리는 내 작은 추억 상자</h1>
        <p>감성과 기술이 어우러진 이 공간에서 나만의 이야기를 쌓아갑니다.</p>

        <div class="buttons flex">
          <button class="btn">이야기 펼치기 😎</button>
          <button class="btn transparent">더 볼래? 👀💖</button>
        </div>

        <div class="videoDiv">
          <video :src="video" autoplay loop muted></video>
        </div>
      </div>

      <div class="middleCard flex">
        <div class="techBox">
          <div class="techStackDiv">
            <div class="techIconDiv flex" @mouseenter="showAll = true" @mouseleave="showAll = false">
              <Icon v-for="(icon, index) in visibleIcons" :key="index" :icon="icon" class="icon"/>
              <div class="moreIcons" v-if="showAll">
                <Icon v-for="(icon, index) in allIcons" :key="'all-' + index" :icon="icon" class="icon"/>
              </div>
            </div>
          </div>
          <div class="solvedAcDiv">
            <a href="https://solved.ac/wlgns2234/" target="_blank">
              <img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=wlgns2234" alt="Solved.ac Profile">
            </a>
          </div>
        </div>

        <div class="githubBox flex">
          <div class="githubGrass">
            <img src="https://ghchart.rshah.org/jeongjjuna" alt="GitHub chart"/>
          </div>
        </div>

      </div>

      <div class="leftCard flex">

        <div class="main flex">

          <div class="textDiv">
            <h1>Commit Diary</h1>

            <div class="flex">
              <span>
                Today <br/> <small>4 Commits</small>
              </span>
              <span>
                This Month <br/> <small>127 Commits</small>
              </span>
            </div>

            <span class="flex link">
              Go to my github
              <Icon icon="pixelarticons:github-2" width="24" height="24"/>
            </span>
          </div>

          <div class="imgDiv">
            <img class="shake-image" :src="inosuke" alt="Image Name">
            <img class="muichiro-image" :src="muichiro" alt="Image Name">
          </div>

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
    </div>
  </div>
</template>

<style scoped lang="scss">
.topSection {
  .headerSection {
    justify-content: space-between;

    .title {
      h1 {
        font-size: var(--h1FontSize);
        color: var(--blackColor);
        font-weight: 700;
      }

      p {
        font-size: var(--normalFontSize);
        color: var(--textColor);
        font-weight: 500;
      }
    }

    .searchBar {
      padding: 1rem 2rem;
      background: var(--whiteColor);
      border-radius: 5px;
      gap: 1rem;
      box-shadow: 0 2px 4px var(--inputColor);

      input {
        border: none;
        outline: none;
        background: none;
      }

      .icon {
        color: var(--textColor);

        &:hover {
          color: var(--primaryColor);
        }
      }


    }

    .timer {
      width: 344px; /* 넉넉하게 고정 */
      height: 48px; /* 세로도 고정해주면 더 안정적 */
      display: flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.5rem 1rem;
      background: var(--whiteColor);
      border-radius: 8px;
      font-family: 'Courier New', monospace;
      font-size: var(--h2FontSize);
      font-weight: 600;
      color: var(--textColor);
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);

      .date, .time {
        display: flex;
        align-items: center;

        .icon {
          margin-right: .5rem;
        }
      }

      .divider {
        opacity: 0.5;
        font-weight: 300;
      }

      .utc {
        font-size: 0.8rem;
        margin-left: auto;
        opacity: 0.6;
      }


    }

    .adminDiv {
      gap: 1rem;

      .icon {
        font-size: var(--biggestFontSize);
        background: var(--whiteColor);
        border-radius: 5px;
        padding: 5px;
        box-shadow: 0 2px 4px var(--inputColor);
        color: var(--textColor);
      }

      .adminImage {
        border: 3px solid var(--whiteColor);
        border-radius: 10px;
        width: 2.5rem;
        overflow: hidden;
        box-shadow: 0 2px 4px var(--inputColor);

        img {
          width: 100%;
          height: 100%;
          border-radius: 10px;
        }
      }
    }
  }

  .cardSection {
    margin-top: 3rem;
    gap: 2rem;

    .rightCard {
      position: relative;
      flex-basis: 70%;
      height: 200px;
      flex-direction: column;
      align-items: flex-start;
      justify-content: center;
      margin: auto;
      padding: 2rem;
      border-radius: 1rem;
      overflow: hidden;

      .videoDiv {
        position: absolute;
        height: 100%;
        width: 100%;
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;

        video {
          width: 100%;
          height: 100%;
          object-fit: cover;
        }
      }

      h1, p, .btn {
        z-index: 100;
      }

      h1 {
        font-size: var(--h1FontSize);
        color: var(--whiteColor);
        font-weight: 800;
      }

      p {
        padding: 1rem;
        color: var(--paleGreen);
        font-weight: 500;
      }

      .buttons {
        gap: 1rem;

        .btn {
          box-shadow: none;
          padding: .8rem 1.5rem;
          color: var(--primaryColor);
          border: 2px solid transparent;
        }

        .transparent {
          background: none;
          border: 2px solid var(--paleGreen);
          color: var(--paleGreen);

          &:hover {
            background: var(--paleGreen);
            color: var(--primaryColor);
          }
        }
      }
    }

    .middleCard {

      .techBox {
        flex-direction: column;

        .techStackDiv {
          position: relative;

          .techIconDiv {
            position: relative;

            .icon {
              height: 40px;
              width: 40px;
              margin: 2px;
              padding: 4px;
              border: 1px solid var(--greyText);
              border-radius: 50%;
              background: var(--whiteColor);
              transition: transform 0.2s ease;

              &:hover {
                transform: scale(1.1);
              }
            }

            .moreIcons {
              position: absolute;
              top: 100%;
              left: 50%;
              transform: translateX(-50%) translateY(10px); // 시작 위치
              margin-top: 10px;
              display: grid;
              grid-template-columns: repeat(4, 1fr);
              gap: 8px;
              background: rgba(255, 255, 255, 0.95);
              padding: 15px;
              border-radius: 10px;
              box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
              z-index: 1000;

              width: fit-content;
              min-width: 200px;

              opacity: 0;
              visibility: hidden;
              transition: opacity 2s ease, transform 2s ease, visibility 2s ease;

              .icon {
                height: 40px;
                width: 40px;
                padding: 4px;
                transition: transform 0.2s ease;

                &:hover {
                  transform: scale(1.1);
                }
              }

              &::before {
                content: "";
                position: absolute;
                top: -10px;
                left: 50%;
                transform: translateX(-50%);
                border-width: 0 10px 10px 10px;
                border-style: solid;
                border-color: transparent transparent rgba(255, 255, 255, 0.95) transparent;
                opacity: 0;
                transition: opacity 2s ease;
              }
            }

            &:hover {
              .moreIcons {
                opacity: 1;
                visibility: visible;
                transform: translateX(-50%) translateY(0); // 원래 위치로 이동

                &::before {
                  opacity: 1;
                }
              }
            }
          }
        }

        .solvedAcDiv {
          height: 160px;
          display: flex;
          justify-content: center;
          align-items: center;
          padding: 0;

          a {
            display: block;
            height: 100%;
          }

          img {
            height: 100%; // 세로에 맞춰줌
            width: auto; // 가로는 비율에 따라 자동
            display: block;
          }
        }

      }

      .githubBox {
        display: none;
        margin-left: 2rem;
      }
    }


    .leftCard {
      flex-basis: 50%;

      .main {
        position: relative;
        padding: 1rem;
        height: 200px;
        border-radius: 1rem;
        justify-content: space-between;

        &::before {
          content: '';
          position: absolute;
          height: 100%;
          width: 86%;
          background: var(--paleGreen);
          left: 0;
          bottom: 0;
          border-radius: 1rem;
        }

        .textDiv {
          white-space: nowrap;
          z-index: 100;

          h1 {
            font-size: var(--h1FontSize);
            padding-bottom: 1rem;
            color: var(--blackColor);
          }

          .flex {
            gap: 1.5rem;
            font-weight: 500;
            color: var(--blackColor);

            small {
              font-weight: var(--normalFontSize);
              display: block;
              color: var(--primaryColor);
              font-weight: 500;
              padding: .5rem 0;
            }
          }

          .link {
            margin-top: 2rem;
            cursor: pointer;

            &:hover {
              color: var(--primaryColor);

              .icon {
                transform: translateX(10px);
                transition: .3s ease;
              }
            }
          }
        }

        .imgDiv {
          display: flex;
          transform: translateY(-20px);

          img {
            width: 200px;
          }

          /* 부드러운 움직임 */
          //@keyframes rotate-shake {
          //  0%   { transform: rotate(-6deg); }
          //  50%  { transform: rotate(6deg); }
          //  100% { transform: rotate(-6deg); }
          //}
          //
          //.shake-image{
          //  animation: rotate-shake 4s infinite ease-in-out;
          //  transform-origin: center center; /* 회전 중심 */
          //}

          /* 와따가따 움직임 */
          @keyframes rotate-shake {
            0% {
              transform: rotate(-6deg);
            }
            100% {
              transform: rotate(6deg);
            }
          }

          .shake-image {
            animation: none;
            transform-origin: center center;
          }

          .shake-image:hover {
            animation: rotate-shake 1s steps(2, end) infinite;
          }

          .muichiro-image {
            height: 124px;
            width: auto;
            align-self: flex-end;
            transform: translateX(-60px);
          }

        }
      }

      .sideBarCard {
        display: none;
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
  }
}

@media screen and (max-width: 1660px) {
  .topSection {
    .cardSection {
      flex-direction: column;

      .rightCard, .leftCard {
        width: 100%;
        flex-basis: 100%;
      }

      .middleCard {
        width: 100%;
        justify-content: space-between;

        .githubBox {
          display: flex;
          flex-grow: 1;

          .githubGrass {
            width: 100%;
            height: 100%;
          }
        }
      }

      .leftCard {
        margin-top: 2rem;
        align-self: flex-start;
        height: 10px;

        .sideBarCard {
          display: block;
        }
      }
    }
  }
}

@media screen and (max-width: 1560px) {
  .headerSection {
    .searchBar {
      display: none;
    }

    .timer {
      display: none !important;
    }
  }
}

@media screen and (max-width: 1300px) {
  .topSection {
    .cardSection {
      .middleCard {
        flex-direction: column;
        align-items: start;

        .githubBox{
          width: 100%;
          margin: 24px 0 24px 0;
        }
      }
    }
  }
}

@media screen and (max-width: 990px) {
  .topSection {
    .headerSection {
      .adminDiv {
        display: none;
      }

      .title {
        text-align: center;
        margin: auto;
      }
    }

    .cardSection {
      .leftCard {
        align-self: flex-end;

        .sideBarCard {
          display: none;
        }
      }

      .middleCard {
        .githubBox{
          display: none;
        }
      }
    }
  }
}

@media screen and (max-width: 620px) {
  .topSection {
    .cardSection {
      .rightCard {
        text-align: center;

        .buttons {
          margin: auto;
          flex-direction: column;

          .btn {
            width: 100%;
          }
        }
      }

      .leftCard {
        .main {
          width: 100%;
          display: flex;
          align-items: center;
          justify-content: center;

          .textDiv {
            margin: auto;
          }

          &::before {
            width: 100% !important;
          }

          .imgDiv {
            display: none;
          }
        }
      }
    }
  }
}
</style>