<script setup lang="ts">
import { ref } from 'vue'

const excuses: string[] = [
  // Kỹ thuật & Dev life
  'Em đang fix bug này, nhưng càng fix nó càng đẻ ra bug khác.',
  'Code chạy trên máy em ngon lành mà, chắc do server.',
  'Mạng nhà em bị cá mập cắn, push code mãi không lên.',
  'Máy em tự nhiên màn hình xanh, đang cài lại Win.',
  'Em quên chưa commit, giờ đang ngồi viết lại.',
  'Git conflict, em đang ngồi gỡ cả buổi sáng nay.',
  'Em đang đợi build xong, cái dự án này build lâu quá.',
  'Em đang đợi test chạy xong, nhiều test case quá.',
  'Em đang đợi deploy lên staging để kiểm tra lại.',
  'Thư viện bên thứ 3 vừa update làm crash cả app.',
  'Em đang đợi stackoverflow trả lời câu hỏi của em.',
  'Em bị lạc trong documentation của cái lib này.',
  'Em đang refactor code cho đẹp, sắp xong rồi (thật ra là chưa).',
  'Em lỡ tay xóa database local, đang ngồi seed lại dữ liệu.',
  'Code cũ viết khó hiểu quá, em đang ngồi đọc lại luồng.',
  'Em đang debug trên IE, anh đợi xíu.',
  'Em đang đợi npm install chạy xong.',
  'Docker của em không start được, đang tìm cách fix.',
  'Em đang đợi key API từ bên đối tác.',
  'Em đang đợi đồng nghiệp review PR.',
  'Em đang đợi design gửi asset mới.',
  'Em đang đợi PO chốt lại requirement, thay đổi xoành xoạch.',

  // Sức khỏe & Đời sống
  'Em bị đau lưng, bệnh nghề nghiệp anh ơi.',
  'Em bị đau mắt, bác sĩ bảo hạn chế nhìn màn hình.',
  'Em bị đau tay, hội chứng ống cổ tay tái phát.',
  'Em bị sốt, đang nằm li bì không dậy nổi.',
  'Em bị ngộ độc thực phẩm, đang ôm nhà vệ sinh.',
  'Nhà em mất điện, laptop thì hết pin.',
  'Nhà em mất mạng, đang dùng 4G mà yếu quá.',
  'Em đang đi khám sức khỏe định kỳ.',
  'Em đang đi tiêm vắc xin.',
  'Em đang đi làm lại giấy tờ tùy thân bị mất.',
  'Em đang đi đám cưới người yêu cũ.',

  // Troll & Khắm bựa
  'Em tưởng hôm nay là Chủ Nhật.',
  'Con mèo nhà em nó nằm lên bàn phím, em không nỡ đuổi.',
  'Hôm nay trời đẹp quá, em không nỡ ngồi code.',
  'Em đang bận giải cứu thế giới trong game.',
  'Em đang đi tìm ý nghĩa cuộc đời, code chỉ là phù du.',
  'Em đang bận suy nghĩ xem trưa nay ăn gì, căng thẳng quá.',
  'Em đang bận tranh luận trên Facebook để bảo vệ công lý.',
  'Em đang bận săn sale Shopee, sắp hết giờ vàng rồi.',
  'Em đang bận xem drama showbiz mới nổi.',
  'Em đang bận xem TikTok, lướt tí mà hết 2 tiếng.',
  'Em đang bận tu luyện võ công để code nhanh hơn.',
  'Em đang đợi vũ trụ gửi tín hiệu để fix bug này.',
  'Em đang bận thiền để tịnh tâm trước khi fix bug.',
  'Em đang bận viết di chúc cho đống code legacy này.',
  'Em đang bận cầu nguyện cho server không sập.',
  'Em đang bận giải mã giấc mơ đêm qua.',
  'Em đang bận đếm kiến để rèn luyện sự kiên nhẫn.',
  'Em đang bận dạy AI code thay em, mà nó chưa học xong.',
  'Em đang bận họp với chính mình để tìm ra giải pháp.',
  'Em đang bận hack NASA (trong mơ).',
]

const currentExcuse = ref<string>(excuses[Math.floor(Math.random() * excuses.length)] || excuses[0] as string)
const isCopied = ref<boolean>(false)

function getRandomExcuse(): void {
  let newExcuse = currentExcuse.value
  while (newExcuse === currentExcuse.value) {
    newExcuse = excuses[Math.floor(Math.random() * excuses.length)] || excuses[0] as string
  }
  currentExcuse.value = newExcuse
  isCopied.value = false
}

function copyToClipboard(): void {
  navigator.clipboard.writeText(currentExcuse.value).then(() => {
    isCopied.value = true
    setTimeout(() => {
      isCopied.value = false
    }, 2000)
  })
}
</script>

<template>
  <div class="min-h-screen bg-bg-deep text-text-primary font-body flex flex-col items-center justify-center p-4 relative overflow-hidden">
    <!-- Decorative background elements -->
    <div class="absolute top-0 left-0 w-full h-full pointer-events-none opacity-20">
      <div class="absolute top-10 left-10 w-32 h-32 border border-accent-coral/20 rounded-full animate-pulse"></div>
      <div class="absolute bottom-20 right-20 w-48 h-48 border border-accent-amber/20 rounded-full animate-pulse delay-700"></div>
    </div>

    <div class="max-w-2xl w-full text-center relative z-10">
      <!-- Issue badge -->
      <div
        class="absolute -top-16 right-0 sm:-right-8 bg-accent-coral text-bg-deep font-display font-bold text-xs tracking-widest px-3 py-1.5 rotate-3 animate-fade-up animate-delay-1 hidden sm:block"
      >
        DEADLINE / EXCUSE
      </div>

      <h1 class="font-display text-3xl sm:text-4xl md:text-5xl font-bold mb-2 animate-fade-up flex items-center justify-center gap-3">
        <span class="text-accent-coral font-display text-2xl tracking-widest">//</span>
        Lý Do Trễ Deadline
      </h1>

      <p class="text-text-secondary mb-8 animate-fade-up animate-delay-1 font-display tracking-wide text-sm">
        Công cụ cứu cánh cho anh em dev mỗi khi bị PM hỏi thăm
      </p>

      <div
        class="bg-bg-surface border border-border-default p-8 md:p-12 shadow-lg relative animate-fade-up animate-delay-2 transition-all duration-300 hover:border-accent-coral hover:shadow-accent-coral/5 group"
      >
        <!-- Decorative quotes -->
        <span
          class="absolute top-4 left-4 text-6xl font-display text-accent-amber/10 select-none group-hover:text-accent-amber/20 transition-colors"
        >
          “
        </span>
        <span
          class="absolute bottom-4 right-4 text-6xl font-display text-accent-amber/10 select-none group-hover:text-accent-amber/20 transition-colors"
        >
          ”
        </span>

        <!-- Background number -->
        <span
          class="absolute top-2 right-4 font-display text-8xl font-bold text-accent-amber/5 select-none pointer-events-none"
        >
          404
        </span>

        <p class="text-xl md:text-3xl font-medium leading-relaxed min-h-[120px] flex items-center justify-center relative z-10">
          {{ currentExcuse }}
        </p>
      </div>

      <!-- Dot divider -->
      <div class="mt-8 mb-8 flex justify-center gap-1.5 animate-fade-up animate-delay-3 opacity-50">
        <span v-for="n in 12" :key="n" class="w-1 h-1 rounded-full bg-border-default" />
      </div>

      <div class="flex flex-col sm:flex-row gap-4 justify-center animate-fade-up animate-delay-3">
        <button
          @click="getRandomExcuse"
          class="px-6 py-3 bg-accent-coral text-bg-deep font-display font-bold tracking-wide hover:bg-accent-coral/90 hover:-translate-y-1 transition-all duration-300 shadow-lg shadow-accent-coral/20 active:scale-95 cursor-pointer"
        >
          Tìm lý do khác
        </button>

        <button
          @click="copyToClipboard"
          class="px-6 py-3 border border-border-default bg-bg-surface text-text-primary font-display font-bold tracking-wide hover:bg-bg-elevated hover:border-accent-amber hover:-translate-y-1 transition-all duration-300 active:scale-95 flex items-center justify-center gap-2 cursor-pointer group"
        >
          <span v-if="isCopied" class="text-accent-sky">Đã copy!</span>
          <span v-else class="group-hover:text-accent-amber transition-colors">Copy lý do này</span>
        </button>
      </div>
    </div>

    <footer class="mt-16 text-center text-text-dim text-sm animate-fade-up animate-delay-4 font-display tracking-wide">
      <router-link to="/" class="hover:text-accent-coral transition-colors link-underline">
        // Quay về trang chủ
      </router-link>
    </footer>
  </div>
</template>
