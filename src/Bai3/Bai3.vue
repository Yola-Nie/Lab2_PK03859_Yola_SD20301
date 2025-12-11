<template>
  <div class="p-3">
    <h2>Nhập điểm trung bình</h2>
    <input type="number" v-model.number="dtb" placeholder="Nhập điểm từ 0 - 10" class="form-control mb-2" />
    <span v-if="dtb >10" >Vui lòng nhập số từ 0 đến 10</span>

    <p>
      Điểm trung bình: {{ dtb }} <br>
      Xếp loại: 
      <span v-if="dtb < 5">Yếu</span>
      <span v-else-if="dtb >= 5 && dtb < 6.5">Trung bình</span>
      <span v-else-if="dtb >= 6.5 && dtb < 7.5">Khá</span>
      <span v-else-if="dtb >= 7.5 && dtb < 9">Giỏi</span>
      <span v-else>Xuất sắc</span>
    </p>
  </div>
</template>

<script setup>
import{ref} from 'vue';
const dtb=ref(0);
</script>