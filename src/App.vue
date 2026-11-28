<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, useTemplateRef } from 'vue'
import Base from './components/base/index.vue'
import List from './components/list/index.vue'
import { resumeSchema, type TEduExperienceList, type TPersonalExperience } from './schemas'

const isChanging = ref(false)

const demoProfile = {
  name: '示例用户',
  tel: '+1 202-555-0142',
  email: 'demo@example.com',
  github: '',
  myInfo: '虚构示例，前端工程师',
}

const name = ref(demoProfile.name)
const tel = ref(demoProfile.tel)
const telHref = computed(() => `tel:${tel.value}`)
const email = ref(demoProfile.email)
const emailHref = computed(() => `mailto:${email.value}`)
const github = ref(demoProfile.github)
const githubHref = computed(() => `https://github.com/${github.value}`)
const myInfo = ref(demoProfile.myInfo)

const getDefaultPersonalExperienceList = (): TPersonalExperience[] => [
  {
    header: '开发能力',
    details: ['使用 Vue、TypeScript 和 CSS 构建响应式界面。'],
  },
  {
    header: '职业经历',
    details: ['示例工作室 · 前端实习生：维护组件文档和交互示例。'],
  },
  {
    header: '项目经历',
    details: ['书签整理器：实现标签筛选、收藏和本地保存。'],
  },
  {
    header: '获奖经历',
    details: ['示例校园设计活动 · 优秀作品。'],
  },
  {
    header: '科研经历',
    details: ['示例课题：比较不同页面布局对信息查找效率的影响。'],
  },
]

const getDefaultEduExperienceList = (): TEduExperienceList => ({
  header: '教育经历',
  details: [['本科: 2020-2024', '示例大学', '软件工程']],
})

const eduExperienceList = ref<TEduExperienceList>(getDefaultEduExperienceList())

const personalExperienceList = ref<TPersonalExperience[]>(getDefaultPersonalExperienceList())
const handleContextMenu = () => {
  if (isChanging.value) {
    setLocalStorageResume()
  }
  isChanging.value = !isChanging.value
}

const personalExperienceListRef = useTemplateRef('personalExperienceListRef')
const moveUpEdu = (index: number) => {
  if (index === 0) return
  const temp = eduExperienceList.value.details[index - 1]
  eduExperienceList.value.details[index - 1] = eduExperienceList.value.details[index]
  eduExperienceList.value.details[index] = temp
}
const clearLocalStorage = () => {
  localStorage.removeItem('resume')
  name.value = demoProfile.name
  tel.value = demoProfile.tel
  email.value = demoProfile.email
  github.value = demoProfile.github
  myInfo.value = demoProfile.myInfo
  eduExperienceList.value = getDefaultEduExperienceList()
  personalExperienceList.value = getDefaultPersonalExperienceList()
  personalExperienceListRef.value?.adjustAllHeights()
}

const getLocalStorageResume = () => {
  const resumeStr = localStorage.getItem('resume')
  if (resumeStr) {
    const res = resumeSchema.safeParse(JSON.parse(resumeStr))
    if (!res.success) {
      console.error('Invalid resume:', res.error)
      return
    }
    const resume = res.data
    name.value = resume.name
    tel.value = resume.tel
    email.value = resume.email
    github.value = resume.github
    myInfo.value = resume.myInfo
    eduExperienceList.value = resume.eduExperienceList
    personalExperienceList.value = resume.personalExperienceList
  }
}

const setLocalStorageResume = () => {
  localStorage.setItem(
    'resume',
    JSON.stringify({
      name: name.value,
      tel: tel.value,
      email: email.value,
      github: github.value,
      myInfo: myInfo.value,
      eduExperienceList: eduExperienceList.value,
      personalExperienceList: personalExperienceList.value,
    }),
  )
}

onMounted(getLocalStorageResume)
onUnmounted(setLocalStorageResume)
</script>

<template>
  <div class="flex w-dvw flex-col items-center">
    <!-- #region Profile -->
    <template v-if="isChanging">
      <button @click="clearLocalStorage">Clear local storage</button>
      <label @contextmenu.prevent="handleContextMenu" class="cursor-pointer">
        <span class="bg-theme-light rounded px-2"> Right click to save your resume </span>
        <input
          v-model="name"
          @contextmenu.prevent="handleContextMenu"
          placeholder="Input your name"
          class="ml-2"
        />
      </label>
      <label>
        <span class="bg-theme-light rounded px-2">
          Input your gender, age, education, expected job
        </span>
        <input
          v-model="myInfo"
          placeholder="Input your gender, age, education, expected job"
          class="ml-2 w-[25vw]"
        />
      </label>
      <div class="my-2 flex w-[80vw] justify-between gap-2">
        <label>
          Tel
          <input v-model="tel" />
        </label>
        <label>
          Email
          <input v-model="email" />
        </label>
        <label>
          GitHub
          <input v-model="github" />
        </label>
      </div>
    </template>
    <template v-else>
      <h1 @contextmenu.prevent="handleContextMenu" class="my-1 cursor-pointer text-xl">
        {{ name }}
      </h1>
      <p>{{ myInfo }}</p>
      <div class="flex w-[80vw] justify-between gap-2">
        <label>
          Tel
          <a :href="telHref" class="hover:bg-theme-light ml-2 rounded">
            {{ tel }}
          </a>
        </label>
        <label>
          Email
          <a :href="emailHref" class="hover:bg-theme-light ml-2 rounded">
            {{ email }}
          </a>
        </label>
        <label v-if="github">
          Github
          <a
            :href="githubHref"
            class="hover:bg-theme-light ml-2 rounded"
            target="_blank"
            rel="noopener"
          >
            {{ githubHref }}
          </a>
        </label>
      </div>
    </template>
    <!-- endregion -->

    <!-- #region Education Experience -->
    <Base>
      <template v-if="isChanging" v-slot:header>
        <input
          :value="eduExperienceList.header"
          @change="
            (e: Event) => {
              eduExperienceList.header = (e.target as HTMLInputElement).value
            }
          "
          placeholder="Education Experience"
        />
      </template>
      <template v-else v-slot:header>
        {{ eduExperienceList.header }}
      </template>

      <template v-if="isChanging">
        <ul>
          <li
            class="flex gap-5"
            v-for="([fromTo, university, major], idx) of eduExperienceList.details"
            :key="idx"
          >
            <div class="flex-1 grid grid-cols-3">
              <input
                :value="fromTo"
                placeholder="From to"
                @change="
                  (e) => (eduExperienceList.details[idx][0] = (e.target as HTMLInputElement).value)
                "
              />

              <input
                :value="university"
                placeholder="University"
                @change="
                  (e) => (eduExperienceList.details[idx][1] = (e.target as HTMLInputElement).value)
                "
              />

              <input
                :value="major"
                placeholder="Major"
                @change="
                  (e) => (eduExperienceList.details[idx][2] = (e.target as HTMLInputElement).value)
                "
              />
            </div>

            <button @click="eduExperienceList.details.splice(idx, 0, ['', '', ''])" class="w-20">
              add
            </button>
            <button @click="moveUpEdu(idx)" class="w-20">moveUp</button>
            <button class="w-20" @click="eduExperienceList.details.splice(idx, 1)">remove</button>
          </li>
        </ul>
      </template>
      <template v-else>
        <ul>
          <li
            v-for="([fromTo, university, major], idx) of eduExperienceList.details"
            class="grid grid-cols-3"
            :key="idx"
          >
            <div>{{ fromTo }}</div>
            <div>{{ university }}</div>
            <div>{{ major }}</div>
          </li>
        </ul>
      </template>
    </Base>
    <!-- endregion -->

    <!-- #region Personal Experience -->

    <List
      :isChanging="isChanging"
      v-model="personalExperienceList"
      ref="personalExperienceListRef"
    />
    <!-- endregion -->
  </div>
</template>
