<template>
    <div class="p-3">
        <h2 style="color:royalblue;">Blog của tôi</h2>
        <div class="bg-light" style="height: 35rem;">
            <div class="bg-light d-flex p-3 gap-4" style="height: 32rem">
                <div class="bg-white card p-2" style="width: 25rem; height:30rem">
                    <p>{{ title }}<span class="bi bi-chat-square-fill">16</span></p>
                    <hr class="my-3" style="border-top: 2px solid black;">
                    <img :src="picture"></img>
                    <p>{{ mota }}</p>
                </div>
                <div class="bg-white card p-2 d-flex flex-column" style="height: 30rem;">
                    <div class="d-flex align-items-center mb-2 flex-fill">
                        <img :src="firstImg" class="img-fluid me-2" style="max-width: 9rem;" />
                        <p class="flex-grow-1 mb-0">{{ firstContent }}</p>
                    </div>
                    <div class="d-flex align-items-center mb-2 flex-fill">
                        <img :src="secondImg" class="img-fluid me-2" style="max-width: 9rem;" />
                        <p class="flex-grow-1 mb-0">{{ secondContent }}</p>
                    </div>
                    <div class="d-flex align-items-center mb-2 flex-fill">
                        <img :src="thirdImg" class="img-fluid me-2" style="max-width: 9rem;" />
                        <p class="flex-grow-1 mb-0">{{ thirdContent }}</p>
                    </div>
                    <div class="d-flex align-items-center mb-2 flex-fill">
                        <img :src="fourthImg" class="img-fluid me-2" style="max-width: 9rem;" />
                        <p class="flex-grow-1 mb-0">{{ fourthContent }}</p>
                    </div>
                </div>
            </div>
            <div class="d-flex justify-content-center">
                <button class="btn btn-primary">Xem thêm</button>
            </div>
        </div>
    </div>
</template>

<script>
export default {
  data() {
    return {
      picture: '',
      title: '',
      mota: '',
      firstContent: '',
      firstImg: '',
      secondImg: '',
      thirdImg: '',
      fourthImg: '',
      secondContent: '',
      thirdContent: '',
      fourthContent: '',
    }
  }
}
</script>