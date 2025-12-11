<template>
  <div class="d-flex align-items-center" style="height: 4rem; background-color:#98AFC7;">
    <div class="mx-5">
      <h5>Energi Pilates</h5>
    </div>
    <div class="d-flex align-items-center">
      <p class="mx-3"><i class="bi bi-list me-2"></i>Bài viết</p>
      <p class="mx-3"><i class="bi bi-film me-2"></i>Video</p>
      <p class="mx-3"><i class="bi bi-info-circle me-2"></i>Giới thiệu</p>
      <p class="mx-3"><i class="bi bi-calendar-event me-2"></i>Sự kiện</p>
      <p class="mx-3"><i class="bi bi-person me-2"></i>Tài khoản</p>
    </div>
    <div class="d-flex align-items-center ms-auto">
      <p class="mx-3">Tiếng Việt</p>
      <p class="mx-3">Tiếng Anh</p>
    </div>
  </div>
  <div class="container my-4 d-flex gap-4">
    <div style="width: 25rem;">
      <AboutMe ref="aboutRef"/>
    </div>
    <div style="width: 50rem; height: 25rem">
      <Blog ref="blogRef"/>
    </div>
  </div>
  <div style="background-color: mediumaquamarine;" class="d-flex p-5 justify-content-center">
    <Job :job="jobData" ref="jobRef"/>
  </div>
  <div>
    <Bai3/>
  </div>
  <div>
    <Bai4/>
  </div>
</template>

<script>
import AboutMe from './Bai1/AboutMe.vue'
import Blog from './Bai1/Blog.vue';
import Job from './Bai2/Job.vue';
import Bai3 from './Bai3/Bai3.vue';
import Bai4 from './Bai4/Bai4.vue';

export default {
  components: { AboutMe, Blog, Job, Bai3, Bai4 },
  data(){
    return{
      jobData:{
        avatar: 'https://tse2.mm.bing.net/th/id/OIP.YoTUWMoKovQT0gCYOYMwzwHaHa?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3',
        diaChi: '4670 Garrett Street',
        quocTich: 'Philadelphia',
        nuoc: 'US',
        sdt: '267-981-2091',
        email:'jason@developer.com',
        web:'www.JasonMBou.com',
        skype:'JasonMBou',
        Linkedln:'JasonMBou',
        facebook:'JasonMBou',
        instagram:'JasonMBou',
        project1:'Jira',
        project2:'Slack',
        project3:'Trello',
        coding1:'HTML, CSS',
        coding2:'JavaScript, jQuery',
        coding3:'Front End frameworks (Angular, Ember, React)',
        coding4:'Responsive UI Design',
        coding5:'WordPress',
        coding6:'Adobe Photoshop',
        coding7:'Visual Studio',
        name:'Jason M. Bourassa',
        content1:'Front End Developer with a keen eye for detail',
        content2:'Seasoned and independent Front End Developer with 5 years of experience in blending the art of design with skill of programming to deliver an immersive and engaging user experience through efficient website development, proactive feature optimization, and relentless debugging Very passionate about aesthetics and Ul design',
        kinhNghiem1: 'Deliver engaging user experience through optimization of images, code, and cross-browser compatibility, increasing Time on Page by +60 seconds for +50 websites',
        kinhNghiem2: 'Expand features, refine code, and improve processes, producing smoother operations and enhancing user engagement',
        kinhNghiem3: 'Designed dynamic and browser compatible pages using HTML5, CSS3, JQuery. and Javascript',
        kinhNghiem4: 'Built single page applications (SPA), responsive web design. Ul using HTML5 grid layouts, CSS3 media queries where its an expression and can be used to either true or false',
        kinhNghiem5: 'Ensure efficient web development by supporting designers and app developers while resolving website performance issues',
        kinhNghiem6: 'Delivered responsive, cross-browser compatible and accessibility compliant websites, achieving 19% faster load time than industry average',
        kinhNghiem7: 'Produced stunning visual elements of web applications by translating UI/UX design wireframes into code while producing high quality, reusable markup using HTML5 and CSS3',
        kinhNghiem8: 'Designing frontend within object-oriented Javascript frameworks like Angular. Js and Ext.Js',
        hocVan: 'Graduated with the highest academy remarks.'
      }
    }
  },
  methods: {
    changeAbout() {
      this.$refs.aboutRef.avatar = 'https://tse2.mm.bing.net/th/id/OIP.YoTUWMoKovQT0gCYOYMwzwHaHa?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3';
      this.$refs.aboutRef.name = 'Nguyễn Văn A';
      this.$refs.aboutRef.info = 'Một thành viên năng động';
      this.$refs.aboutRef.chamngon = 'Cuộc sống là những gì bạn tạo ra!';
    },
    changeBlog() {
      this.$refs.blogRef.picture = 'https://tse2.mm.bing.net/th/id/OIP.iDHqmavCgTnT8MyvLjHDFQHaE8?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3';
      this.$refs.blogRef.title = 'Phương pháp tập Pilates giúp phục hồi chấn thương cột sống';
      this.$refs.blogRef.mota = 'Ngoài việc giúp duy trì vớc dâng cải thiện sự linh hoạt, đèo đại cho người tập, Pilates giúp cơ bắp và các khớp mọc dài hơn, kéo giản';
      this.$refs.blogRef.firstContent = 'CBiết ơn đời đời sẽ thương ta';
      this.$refs.blogRef.firstImg ='https://norskemagasinet.com/wp-content/uploads/sites/5/2021/04/shutterstock_548138944-copy-scaled.jpg';
      this.$refs.blogRef.secondImg ='https://suckhoedoisong.qltns.mediacdn.vn/Images/thanhloan/2016/06/05/tac-dung-cua-qua-cam-1.jpg';
      this.$refs.blogRef.thirdImg='https://tse4.mm.bing.net/th/id/OIP.I2Mpbm6Ei3g0CbueMKS7IQHaD6?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3';
      this.$refs.blogRef.fourthImg='https://tse1.mm.bing.net/th/id/OIP.ztbfY6RwEqPl7FoRHhbvogHaE8?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3';
      this.$refs.blogRef.secondContent='9 tác dụng tuyệt vời của quả cam';
      this.$refs.blogRef.thirdContent='10 công dụng bất ngờ của dầu dừa';
      this.$refs.blogRef.fourthContent='Lợi ích khi ăn rau mỗi ngày';
    },
    updateJob() {
      const job = this.$refs.jobRef;
      Object.keys(this.jobData).forEach(key => {
        job[key] = this.jobData[key];
      });
    }
  },
  mounted() {
    this.changeAbout()
    this.changeBlog()
    this.updateJob()
  },
}
</script>
