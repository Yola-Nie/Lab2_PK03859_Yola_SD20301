<template>
    <div class="d-flex m-5" style="border: 1px solid black; border-radius: 0.5%;">
        <div class="p-3 m-3">
            <h2>Form đăng ký thông tin</h2>
            <div class="card p-3" style="width: 30rem; height: 42rem;">
                <div class="mb-3">
                    <label>Họ và tên</label><br/>
                    <input class="form-control" type="text" v-model="hoTen"/>
                </div>
                <div class="mb-3">
                    <label>Email</label><br/>
                    <input class="form-control" type="email" v-model="email"/>
                </div>
                <div class="mb-3"> 
                    <label>Số điện thoại</label><br/>
                    <input class="form-control" type="tel" v-model="sdt"/>
                </div>
                <div class="mb-3">
                    <label>Mật khẩu</label><br/>
                    <input class="form-control" type="password" v-model="matKhau"/>
                </div>
                <div class="mb-3">
                    <label>Xác nhận mật khẩu</label><br/>
                    <input class="form-control" type="password" v-model="xacNhanMK"/>
                    <p v-if="xacNhanMK && matKhau !== xacNhanMK" style="color:red">Mật khẩu không khớp!</p>
                </div>
                <div class="d-flex mb-3">
                    <label class="me-3">Giới tính</label>
                    <div>
                        <input class="form-check-input" type="radio" value="Nam" v-model="gioiTinh"></input>
                        <label class="me-3">Nam</label>
                        <input class="form-check-input" type="radio" value="Nữ" v-model="gioiTinh"></input>
                        <label>Nữ</label>
                    </div>
                </div>
                <div class="mb-3">
                    <label>Ngôn ngữ</label><br/>
                    <select v-model="ngonNgu" class="form-control">
                        <option value="English">English</option>
                        <option value="Tiếng việt">Tiếng việt</option>
                    </select>
                </div>
                <div class="mb-3">
                    <input type="checkbox" id="agree" v-model="agreed"/>
                    <label for="agree">Tôi đồng ý các điều khoản</label>
                    <p v-if="agreed"></p>
                    <p v-else>Vui lòng đồng ý điều khoản</p>
                </div>
                <button class="btn btn-primary">Đăng ký</button>
            </div>
        </div>
        <div class="p-3 m-3">
            <h2>Form Đăng Nhập</h2>
            <div class="card p-3" style="width: 26rem; height: 15rem;">
                <div class="mb-3">
                    <label>Email</label><br/>
                    <input class="form-control" type="email" v-model="email"/>
                </div>
                <div class="mb-3">
                    <label>Mật khẩu</label><br/>
                    <input class="form-control" type="password" v-model="matKhau"/>
                </div>
                <button @click="login" class="btn btn-primary">Đăng nhập</button>
                <p class="m-1" :style="{ color: messageColor }">{{ message }}</p>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'
const hoTen = ref('')
const email = ref('')
const sdt = ref('')
const matKhau = ref('')
const xacNhanMK = ref('')
const agreed = ref(false)
const gioiTinh = ref('')
const ngonNgu = ref('')
const message = ref('')
const messageColor=ref('')
const login = () => {
  if (email.value === 'admin' && matKhau.value === '123456') {
    message.value = 'Đăng nhập thành công!'
    messageColor.value = 'green'
  } else {
    message.value = 'Đăng nhập thất bại!'
    messageColor.value = 'red'
  }
}
</script>
