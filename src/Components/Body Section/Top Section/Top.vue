<script setup lang="ts">
import profile from '/Assets/profile.png'
import inosuke from '/Assets/inosuke.png'
import video from '/Assets/video.mp4'
import {Icon} from "@iconify/vue";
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
    gap: 1rem;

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
          width: 100%;
          background: var(--paleGreen);
          left: 0;
          bottom: 0;
          border-radius: 1rem;
        }

        .textDiv {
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
            animation: rotate-shake 1s steps(2, end) infinite;
            transform-origin: center center;
          }

        }
      }
    }
  }
}
</style>