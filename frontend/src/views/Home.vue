<template>
  <div>
    <AppHeader />

    <section 
  class="bg-cover bg-center text-white relative overflow-hidden" 
  style="background-image: url('https://images.unsplash.com/photo-1550399105-c49f131da415?fit=crop&w=1920&q=80');">
  
  <div class="absolute inset-0 bg-gradient-to-b from-indigo-900 via-indigo-900/90 to-black/80"></div> 
  
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 relative z-10"> 
    <div class="text-center">
      
      <h1 class="text-4xl md:text-6xl font-extrabold mb-4 animate-fade-in drop-shadow-lg 
                 bg-clip-text text-transparent bg-gradient-to-r from-white to-indigo-300">
        Khám Phá Kho Tàng Sách Vô Tận 
      </h1>

      <p class="text-xl md:text-2xl mb-10 text-slate-200 animate-fade-in-delay font-light">
        <i>"Tri thức là ánh sáng dẫn lối cho mọi hành trình."</i>
      </p>

      <div class="flex flex-col sm:flex-row gap-4 justify-center animate-fade-in-delay-2">
        
        <router-link to="/books">
          <BaseButton 
            variant="primary" 
            size="xl" 
            class="bg-indigo-600 hover:bg-indigo-700 border-indigo-600 text-white shadow-xl transition duration-300 transform hover:scale-105"
          > 
            Khám phá tri thức
          </BaseButton>
        </router-link>

        <router-link v-if="!authStore.isAuthenticated" to="/register">
          <BaseButton 
            variant="secondary" 
            size="xl" 
            class="text-white hover:bg-white/10 bg-transparent border border-white/70 transition duration-300"
          >
            Đăng ký thành viên
          </BaseButton>
        </router-link>
      </div>
    </div>
  </div>
</section>
    <section class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900 mb-4 animate-fade-in">Vì Sao Chọn Thư Viện Của Chúng Tôi?</h2>
          <p class="text-xl text-gray-600 animate-fade-in-delay">Trải nghiệm mượn sách hiện đại, tiện lợi và hiệu quả.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
          <div class="text-center animate-scale-in p-6 bg-white shadow-lg rounded-xl transition duration-300 hover:shadow-2xl" style="animation-delay: 0.1s">
            <div class="w-16 h-16 bg-indigo-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-indigo-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Kho Tàng Khổng Lồ</h3>
            <p class="text-gray-600">Hàng ngàn đầu sách quý hiếm từ nhiều lĩnh vực.</p>
          </div>

          <div class="text-center animate-scale-in p-6 bg-white shadow-lg rounded-xl transition duration-300 hover:shadow-2xl" style="animation-delay: 0.25s">
            <div class="w-16 h-16 bg-indigo-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-indigo-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Thủ Tục Đơn Giản</h3>
            <p class="text-gray-600">Quy trình mượn sách trực tuyến nhanh chóng, tiện lợi.</p>
          </div>

          <div class="text-center animate-scale-in p-6 bg-white shadow-lg rounded-xl transition duration-300 hover:shadow-2xl" style="animation-delay: 0.4s">
            <div class="w-16 h-16 bg-indigo-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-indigo-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Quản Lý Minh Bạch</h3>
            <p class="text-gray-600">Dễ dàng theo dõi lịch sử và thời hạn trả sách.</p>
          </div>
        </div>
      </div>
    </section>

    <section class="py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center mb-10">
          <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900 animate-fade-in">Những Cuốn Sách Đang Thịnh Hành</h2>
          <router-link to="/books" class="text-indigo-600 hover:text-indigo-800 font-semibold transition duration-200">
            Xem tất cả →
          </router-link>
        </div>

        <div v-if="booksStore.isLoading" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
          <div v-for="i in 4" :key="i" class="animate-pulse">
            <div class="bg-gray-300 h-64 rounded-lg mb-4"></div>
            <div class="h-4 bg-gray-300 rounded mb-2"></div>
            <div class="h-4 bg-gray-300 rounded w-3/4"></div>
          </div>
        </div>

        <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
          <BookCard
            v-for="(book, index) in popularBooks"
            :key="book._id"
            :book="book"
            class="animate-scale-in"
            :style="`animation-delay: ${index * 0.15}s`"
          />
        </div>
      </div>
    </section>

    <section class="bg-indigo-900 text-white py-20 animate-fade-in">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-3xl md:text-4xl font-extrabold mb-4">Bắt Đầu Hành Trình Khai Phá Tri Thức</h2>
        <p class="text-xl mb-10 text-indigo-200">Đăng ký ngay để trở thành thành viên của cộng đồng yêu sách.</p>

        <router-link v-if="!authStore.isAuthenticated" to="/register">
          <BaseButton variant="secondary" size="xl" class="text-blue hover:bg-indigo-700 border border-white"> Đăng ký miễn phí </BaseButton>
        </router-link>

        <router-link v-else to="/books">
          <BaseButton variant="secondary" size="xl" class="text-black hover:bg-indigo-700 border border-white"> Khám phá thư viện </BaseButton>
        </router-link>
      </div>
    </section>
  </div>
</template>
<script setup lang="ts">
import { ref, onMounted } from "vue";
import { useAuthStore } from "@/stores/auth";
import { useBooksStore } from "@/stores/books";
import AppHeader from "@/components/layout/AppHeader.vue";
import BaseButton from "@/components/common/BaseButton.vue";
import BookCard from "@/components/books/BookCard.vue";

const authStore = useAuthStore();
const booksStore = useBooksStore();

const popularBooks = ref([]);

onMounted(async () => {
  try {
    // Giả định bạn có thể thay đổi cách lấy sách phổ biến nếu cần
    await booksStore.fetchBooks({ limit: 4, sortBy: "createdAt", sortOrder: "desc" }); 
    popularBooks.value = booksStore.books;
  } catch (error) {
    console.error("Error fetching popular books:", error);
  }
});
</script>

<style>
/* Fade In */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fadeIn 0.8s ease forwards;
}
.animate-fade-in-delay {
  animation: fadeIn 0.8s ease forwards;
  animation-delay: 0.2s;
}
.animate-fade-in-delay-2 {
  animation: fadeIn 0.8s ease forwards;
  animation-delay: 0.4s;
}

/* Scale In */
@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}
.animate-scale-in {
  animation: scaleIn 0.6s ease forwards;
}
</style>