<style scoped>
.hover:hover{
    background-color: royalblue;
}
.muc{
    background-color: blue;
    color: white;
    padding: 2px 6px;
    border-radius: 25%;
    display: inline-block;
}
</style>
<template>
  <div class="p-3" style="width: 300px;">
    <h2 style="color:royalblue;">Về tôi</h2>
    <div class="card align-items-center p-3 bg-light shadow" style="width: 25rem;">
        <img :src="avatar" alt="Avatar" class="rounded-circle mt-5" style="width: 16em; height: 16em;" />
        <div class="me-auto mt-5" style="width: 18em;">
            <h5 class="mb-3">Giới thiệu bản thân</h5>
            <p>{{ name }}, {{ info }}</p>
            <p>{{ chamngon }}</p>
        </div>
    </div>
    <div style="width: 25rem;">
        <h2 style="color:royalblue;">Chuyên mục</h2>
        <ul class="list-unstyled">
            <li class="border p-2 rounded hover d-flex align-items-center">Chế độ tập<span class="muc ms-auto">12</span></li>
            <li class="border p-2 rounded hover d-flex align-items-center">Chế độ dinh dưỡng<span class="muc ms-auto">15</span></li>
            <li class="border p-2 rounded hover d-flex align-items-center">Cẩm nang cuộc sống<span class="muc ms-auto">99</span></li>
        </ul>
    </div>
  </div>
</template>

<script>
export default {
data() {
    return {
      avatar: '',
      name: '',
      info: '',
      chamngon: ''
    }
  }
}
</script>
