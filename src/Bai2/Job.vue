<template>
    <div style="background-color: mediumaquamarine; width: 27rem;">
        <div class="text-center py-3">
            <img :src="job.avatar" style="border-radius: 50%; width: 20rem;"/>
        </div>
        <div class="p-5">
            <div>
                <p>{{ job.diaChi }}</p>
                <p>{{ job.quocTich }}</p>
                <p>{{ job.nuoc }}</p>
                <p>Tel {{ job.sdt }}</p>
                <p>{{ job.email }}</p>
                <p>{{ job.web }}</p>
                <p><span class="bi bi-skype"></span> {{ job.skype }}</p>
                <p><span class="bi bi-linkedin"></span> {{ job.Linkedln }}</p>
                <p><span class="bi bi-facebook"></span> {{ job.facebook }}</p>
                <p><span class="bi bi-instagram"></span> {{ job.instagram }}</p>
            </div>
            <hr style="border:2px solid black;"></hr>
            <div>
                <h5>Project Management</h5>
                <p>{{ job.project1 }}</p>
                <p>{{ job.project2 }}</p>
                <p>{{ job.project3 }}</p>
            </div>
            <hr style="border:2px solid black;"></hr>
            <div>
                <h5>Design & Coding</h5>
                <p>{{ job.coding1 }}</p>
                <p>{{ job.coding2 }}</p>
                <p>{{ job.coding3 }}</p>
                <p>{{ job.coding4 }}</p>
                <p>{{ job.coding5 }}</p>
                <p>{{ job.coding6 }}</p>
                <p>{{ job.coding7 }}</p>
            </div>
        </div>
    </div>
    <div class="p-5 bg-white" style="width: 50rem">
        <h3>{{ job.name }}</h3>
        <h4>{{ job.content1 }}</h4>
        <div>
            <h4>Profile</h4>
            <p>{{ job.content2 }}</p>
        </div>
        <div>
            <h4>Experience</h4>
            <div>
                <h5 class="fw-bold">Front End Developer/ Henser Ltd.</h5>
                <p>{{ job.quocTich }}</p>
                <ul>
                    <li>{{ job.kinhNghiem1 }}</li>
                    <li>{{ job.kinhNghiem2 }}</li>
                    <li>{{ job.kinhNghiem3 }}</li>
                    <li>{{ job.kinhNghiem4 }}</li>
                    <li>{{ job.kinhNghiem5 }}</li>
                </ul>
            </div>
            <div>
                <h5 class="fw-bold">Front End Developer/ Henser Ltd.</h5>
                <p>{{ job.quocTich }}</p>
                <ul>
                    <li>{{ job.kinhNghiem6 }}</li>
                    <li>{{ job.kinhNghiem7 }}</li>
                    <li>{{ job.kinhNghiem8 }}</li>
                </ul>
            </div>
        </div>
        <hr style="border: 2px solid black;"/>
        <div>
            <h4>Education</h4>
            <p class="fw-bold"></p>
            <ul>
                <li>{{ job.hocVan }}</li>
            </ul>
        </div>
    </div>
</template>
<script>
export default {
  name: "Job",
  props: {
    job: Object
  },
  methods: {
    updateJob(newJob) {
      Object.assign(this.job, newJob);
    }
  }
};
</script>