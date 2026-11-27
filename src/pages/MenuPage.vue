<template>
  <q-page class="bg-grey-1 q-py-xl q-px-md">
    <div class="q-mx-auto" style="max-width: 1100px">
      <div class="text-center q-mb-xl">
        <div class="text-overline text-purple text-weight-bold" style="letter-spacing: 2px">
          SOUNDCHOICE GUIDE
        </div>
        <h1 class="text-h4 text-weight-bolder text-dark q-mt-xs q-mb-sm">
          Headphone & Earphone Categories
        </h1>
        <p class="text-body1 text-grey-7">ทำความรู้จักหูฟังแต่ละประเภทก่อนเลือกอ่านหรือเขียนรีวิวในคอมมูนิตี้</p>
      </div>

      <div class="row q-col-gutter-lg">
        <div v-for="item in gearTypes" :key="item.title" class="col-12 col-sm-6">
          <q-card flat bordered class="bg-white full-height" style="border-radius: 12px">
            <q-card-section class="q-pa-lg">
              <div class="row items-center q-gutter-sm q-mb-sm">
                <q-avatar :color="item.color" text-color="white" :icon="item.icon" size="42px" />
                <div>
                  <div class="text-h6 text-weight-bold">{{ item.title }}</div>
                  <div class="text-caption text-grey-6">{{ item.subtitle }}</div>
                </div>
              </div>
              <p class="text-body2 text-grey-8 q-mt-md q-mb-none" style="line-height: 1.7">
                {{ item.description }}
              </p>
            </q-card-section>
          </q-card>
        </div>
      </div>

      <div class="text-center q-mt-xl">
        <q-btn
          color="purple"
          unelevated
          rounded
          no-caps
          size="lg"
          icon="rate_review"
          label="Explore Headphone Reviews"
          to="/reviews"
        />
      </div>
    </div>
  </q-page>
</template>

<script setup>
const gearTypes = [
  {
    title: 'In-Ear (IEM)',
    subtitle: 'หูฟังสอดในช่องหู',
    icon: 'hearing',
    color: 'red-7',
    description:
      'กันเสียงรบกวนภายนอกได้ดี เก็บรายละเอียดเสียงและมิติเครื่องดนตรีได้ชัดเจน เหมาะทั้งฟังเพลงจริงจังและพกพา',
  },
  {
    title: 'Earbud',
    subtitle: 'หูฟังวางบนใบหู',
    icon: 'earbuds',
    color: 'grey-8',
    description: 'สวมใส่สบาย ไม่อึดอัดช่องหู ให้เวทีเสียงโปร่งกว้างเป็นธรรมชาติ เหมาะกับการฟังสบาย ๆ เป็นเวลานาน',
  },
  {
    title: 'Over-Ear',
    subtitle: 'หูฟังครอบเต็มใบหู',
    icon: 'headphones',
    color: 'amber-8',
    description: 'ให้มิติเสียงและเบสที่เต็มอิ่ม เวทีเสียงกว้าง รองรับการใช้งานทั้งฟังเพลงในบ้าน ทำงาน และตัดต่อเสียง',
  },
  {
    title: 'Wireless / TWS',
    subtitle: 'หูฟังไร้สายและ True Wireless',
    icon: 'bluetooth_audio',
    color: 'dark',
    description:
      'คล่องตัว ไร้สายเกะกะ รองรับฟีเจอร์ยุคใหม่อย่าง ANC, Transparency Mode และเชื่อมต่อสมาร์ตโฟนได้สะดวก',
  },
]
</script>
