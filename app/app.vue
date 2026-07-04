<script setup lang="ts">
import { onMounted } from "vue";
import AOS from "aos";

const socialLinks = [
  {
    title: "LinkedIn",
    icon: "fab fa-linkedin",
    url: "https://www.linkedin.com/in/michele-montesi-0b4312291",
  },
  {
    title: "GitHub",
    icon: "fab fa-github",
    url: "https://github.com/MicheleMontesi",
  },
];

const profile = {
  name: "Michele Montesi",
  title: "Backend & Full-Stack Developer",
  avatar: "/images/avatar.png",
  resumeUrl: "/michele-montesi-resume.pdf",
  about:
    "Backend engineer with expertise in ASP.NET Core, relational data solutions, and Azure workloads. Experience modernizing cooperative and publishing products, securing identity flows with Keycloak or OAuth2, and working with a DevOps team to automate dispatching deployments.",
  details: [
    { label: "Birthdate", value: "03/06/2000" },
    { label: "Email", value: "michelemontesi36@gmail.com" },
    { label: "City", value: "Cesena (FC), Italy" },
    { label: "Languages", value: "Italian, English" },
  ],
};

const skillCategories = [
  {
    title: "Programming Languages",
    items: [
      { name: "C#", percent: 95, color: "bg-primary", delay: 100 },
      { name: "Python", percent: 85, color: "bg-primary", delay: 150 },
      { name: "Kotlin", percent: 80, color: "bg-primary", delay: 200 },
      { name: "Java", percent: 80, color: "bg-primary", delay: 250 },
      { name: "Go", percent: 75, color: "bg-primary", delay: 300 },
      { name: "C / C++", percent: 70, color: "bg-primary", delay: 350 },
      { name: "Dart", percent: 60, color: "bg-primary", delay: 400 },
    ],
  },
  {
    title: "Frameworks & Platforms",
    items: [
      { name: "ASP.NET Core", percent: 95, color: "bg-success", delay: 100 },
      {
        name: "Entity Framework Core",
        percent: 90,
        color: "bg-success",
        delay: 150,
      },
      { name: "Angular", percent: 85, color: "bg-success", delay: 200 },
      { name: "Vue.js / Nuxt", percent: 75, color: "bg-success", delay: 250 },
      { name: "SvelteKit", percent: 75, color: "bg-success", delay: 350 },
      { name: "Django", percent: 75, color: "bg-success", delay: 400 },
      { name: "Flutter", percent: 70, color: "bg-success", delay: 450 },
      {
        name: "Ionic & Capacitor",
        percent: 80,
        color: "bg-success",
        delay: 500,
      },
    ],
  },
  {
    title: "Cloud, DevOps & Security",
    items: [
      { name: "Microsoft Azure", percent: 85, color: "bg-info", delay: 100 },
      { name: "Docker & Swarm", percent: 90, color: "bg-info", delay: 150 },
      { name: "Ansible", percent: 75, color: "bg-info", delay: 200 },
      { name: "Teleport", percent: 90, color: "bg-info", delay: 250 },
      {
        name: "Nginx & Let's Encrypt",
        percent: 75,
        color: "bg-info",
        delay: 300,
      },
      {
        name: "Keycloak & OAuth2",
        percent: 85,
        color: "bg-info",
        delay: 400,
      },
      {
        name: "Active Directory / Radius",
        percent: 80,
        color: "bg-info",
        delay: 350,
      },
      { name: "Git & CI Workflows", percent: 90, color: "bg-info", delay: 400 },
    ],
  },
  {
    title: "Data & Infrastructure",
    items: [
      { name: "SQL Server", percent: 90, color: "bg-warning", delay: 100 },
      { name: "PostgreSQL", percent: 90, color: "bg-warning", delay: 150 },
      { name: "MySQL", percent: 90, color: "bg-warning", delay: 200 },
      { name: "Redis", percent: 85, color: "bg-warning", delay: 250 },
      {
        name: "MinIO Object Storage",
        percent: 80,
        color: "bg-warning",
        delay: 300,
      },
    ],
  },
];

const experiences = [
  {
    role: "Backend Developer (ASP.NET)",
    company: "BRG - Cesenatico, Italy",
    duration: "Apr 2025 - Present",
    description:
      "Creating scalable APIs utilizing ASP.NET Core and EF Core, tuning SQL Server, deploying services to Microsoft Azure, contributing to Hoteldoor architecture and development, and employing Redis caching and Azure Service Bus.",
  },
  {
    role: "Full-Stack Developer",
    company: "Cooperativa Sole - Gatteo, Italy",
    duration: "Sep 2024 - Apr 2025",
    description:
      "Developed management software using C#and Angular, produced RESTful APIs, designed an authentication solution using Keycloak with OAuth2 and OpenID Connect, and designed the frontend/back-end architecture around workflows for a co-operative workspace.",
  },
  {
    role: "Full-Stack Developer",
    company: "EGAF Edizioni SRL - Forlì, Italy",
    duration: "Oct 2023 - Aug 2024",
    description:
      "Streamlined data management practices on web, desktop, and mobile applications using C#, Angular, Ionic, and Capacitor, exposing REST APIs for integrations, and implementing secure SSO experiences.",
  },
  {
    role: "Trainee Developer",
    company: "University of Bologna - Cesena Campus",
    duration: "Jun 2023 - Sep 2023",
    description:
      "Facilitated DevOps automation using Ansible and Docker Swarm, configuring FreeIPA/AD/Radius authentication, and deploying Teleport and Nginx with Let's Encrypt for secure access.",
  },
];

const education = [
  {
    title: "Bachelor's in Computer Engineering and Computer Science",
    place: "University of Bologna - Cesena Campus",
    duration: "Jul 2020 - Jul 2025",
    description:
      "Teleport, a service for secure access to laboratory PCs and campus applications.",
  },
];

useHead({
  title: "Michele Montesi - Software Engineer",
  htmlAttrs: { lang: "en-US" },
  link: [
    { rel: "icon", type: "image/x-icon", href: "/favicon.ico" },
    { rel: "preconnect", href: "https://fonts.gstatic.com", crossorigin: "" },
    {
      rel: "preload",
      as: "style",
      href: "https://fonts.googleapis.com/css2?family=Poppins:wght@600&family=Roboto:wght@300;400;500;700&display=swap",
    },
    {
      rel: "stylesheet",
      href: "https://fonts.googleapis.com/css2?family=Poppins:wght@600&family=Roboto:wght@300;400;500;700&display=swap",
      media: "print",
      onload: "this.media='all'",
    },
    { rel: "stylesheet", href: "/css/font-awesome/css/all.min.css" },
    { rel: "stylesheet", href: "/css/bootstrap.min.css" },
    { rel: "stylesheet", href: "/css/aos.css" },
    { rel: "stylesheet", href: "/css/main.css" },
    { rel: "stylesheet", href: "/css/print.css", media: "print" },
  ],
  meta: [
    {
      name: "description",
      content:
        "Resume and portfolio of Michele Montesi, backend & full-stack developer focused on ASP.NET Core, Azure, and secure identity flows.",
    },
    {
      property: "og:title",
      content: "Michele Montesi - Backend & Full-Stack Developer",
    },
    {
      property: "og:description",
      content:
        "Explore Michele Montesi's experience across ASP.NET Core, Angular, Azure, and Keycloak/OAuth2 projects.",
    },
    { property: "og:type", content: "website" },
    { property: "og:url", content: "https://michelemontesi.com" },
    {
      property: "og:image",
      content: "https://michelemontesi.com/images/avatar.png",
    },
    { name: "twitter:card", content: "summary_large_image" },
    {
      name: "twitter:title",
      content: "Michele Montesi - Backend & Full-Stack Developer",
    },
    {
      name: "twitter:description",
      content:
        "Resume snapshot with skills in ASP.NET Core, Azure, Angular, and secure identity platforms.",
    },
    {
      name: "twitter:image",
      content: "https://michelemontesi.com/images/avatar.png",
    },
  ],
  noscript: [
    {
      innerHTML:
        "<style>[data-aos]{opacity:1!important;transform:translate(0) scale(1)!important;}</style>",
    },
  ],
});

onMounted(() => {
  AOS.init({
    anchorPlacement: "top-bottom",
    duration: 1000,
  });
});
</script>

<template>
  <div id="top">
    <header class="d-print-none">
      <div class="container text-center text-lg-left">
        <div class="py-3 clearfix">
          <h1 class="site-title mb-0">{{ profile.name }}</h1>
          <div class="site-nav">
            <nav role="navigation">
              <ul class="nav justify-content-center">
                <li
                  class="nav-item"
                  v-for="link in socialLinks"
                  :key="link.title"
                >
                  <a
                    class="nav-link"
                    :href="link.url"
                    :title="link.title"
                    target="_blank"
                    rel="noreferrer"
                  >
                    <i :class="link.icon" />
                    <span class="menu-title sr-only">{{ link.title }}</span>
                  </a>
                </li>
              </ul>
            </nav>
          </div>
        </div>
      </div>
    </header>
    <div class="page-content">
      <div class="container">
        <div class="cover shadow-lg bg-white">
          <div class="cover-bg p-3 p-lg-4 text-white">
            <div class="row">
              <div class="col-lg-4 col-md-5">
                <div class="avatar hover-effect bg-white shadow-sm p-1">
                  <img
                    :src="profile.avatar"
                    width="200"
                    height="200"
                    alt="Profile avatar"
                  />
                </div>
              </div>
              <div class="col-lg-8 col-md-7 text-center text-md-start">
                <h2 class="h1 mt-2" data-aos="fade-left" data-aos-delay="0">
                  {{ profile.name }}
                </h2>
                <p data-aos="fade-left" data-aos-delay="100">
                  {{ profile.title }}
                </p>
                <div
                  class="d-print-none"
                  data-aos="fade-left"
                  data-aos-delay="200"
                >
                  <a
                    class="btn btn-light text-dark shadow-sm mt-1 me-1"
                    :href="profile.resumeUrl"
                    target="_blank"
                    rel="noreferrer"
                  >
                    Download CV
                  </a>
                </div>
              </div>
            </div>
          </div>
          <div class="about-section pt-4 px-3 px-lg-4 mt-1">
            <div class="row">
              <div class="col-md-6">
                <h2 class="h3 mb-3">About Me</h2>
                <p>{{ profile.about }}</p>
              </div>
              <div class="col-md-6 col-lg-5 offset-lg-1">
                <div class="row mt-2">
                  <template
                    v-for="detail in profile.details"
                    :key="detail.label"
                  >
                    <div class="col-sm-4">
                      <div class="pb-1">{{ detail.label }}</div>
                    </div>
                    <div class="col-sm-8">
                      <div class="pb-1 text-secondary">{{ detail.value }}</div>
                    </div>
                  </template>
                </div>
              </div>
            </div>
          </div>
          <hr class="d-print-none" />
          <div class="skills-section px-3 px-lg-4">
            <h2 class="h3 mb-3">Professional Skills</h2>
            <div
              class="skill-category mb-4"
              v-for="category in skillCategories"
              :key="category.title"
            >
              <h3 class="h5 text-uppercase text-secondary mb-3">
                {{ category.title }}
              </h3>
              <div class="row">
                <div
                  class="col-md-6 mb-3"
                  v-for="skill in category.items"
                  :key="skill.name"
                >
                  <div class="d-flex justify-content-between">
                    <span>{{ skill.name }}</span>
                    <span class="text-secondary">{{ skill.percent }}%</span>
                  </div>
                  <div class="progress my-1">
                    <div
                      class="progress-bar"
                      :class="skill.color"
                      role="progressbar"
                      data-aos="zoom-in-right"
                      data-aos-anchor=".skills-section"
                      :data-aos-delay="skill.delay"
                      :style="{ width: `${skill.percent}%` }"
                      :aria-valuenow="skill.percent"
                      aria-valuemin="0"
                      aria-valuemax="100"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
          <hr class="d-print-none" />
          <div class="work-experience-section px-3 px-lg-4">
            <h2 class="h3 mb-4">Work Experience</h2>
            <div class="timeline">
              <div
                class="timeline-card timeline-card-primary card shadow-sm"
                v-for="job in experiences"
                :key="job.role"
              >
                <div class="card-body">
                  <div class="h5 mb-1">
                    {{ job.role }}
                    <span class="text-muted h6">at {{ job.company }}</span>
                  </div>
                  <div class="text-muted text-small mb-2">
                    {{ job.duration }}
                  </div>
                  <div>{{ job.description }}</div>
                </div>
              </div>
            </div>
          </div>
          <hr class="d-print-none" />
          <div class="page-break"></div>
          <div class="education-section px-3 px-lg-4 pb-4">
            <h2 class="h3 mb-4">Education</h2>
            <div class="timeline">
              <div
                class="timeline-card timeline-card-success card shadow-sm"
                v-for="item in education"
                :key="item.title"
              >
                <div class="card-body">
                  <div class="h5 mb-1">
                    {{ item.title }}
                    <span class="text-muted h6">from {{ item.place }}</span>
                  </div>
                  <div class="text-muted text-small mb-2">
                    {{ item.duration }}
                  </div>
                  <div v-if="item.description">
                    <strong>Dissertation Title:</strong> {{ item.description }}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <footer class="pt-4 pb-4 text-muted text-center d-print-none">
      <div class="container">
        <div class="my-3">
          <div class="h4">{{ profile.name }}</div>
          <div class="footer-nav">
            <nav role="navigation">
              <ul class="nav justify-content-center">
                <li
                  class="nav-item"
                  v-for="link in socialLinks"
                  :key="`footer-${link.title}`"
                >
                  <a
                    class="nav-link"
                    :href="link.url"
                    :title="link.title"
                    target="_blank"
                    rel="noreferrer"
                  >
                    <i :class="link.icon" />
                    <span class="menu-title sr-only">{{ link.title }}</span>
                  </a>
                </li>
              </ul>
            </nav>
          </div>
        </div>
      </div>
    </footer>
    <NuxtRouteAnnouncer />
  </div>
</template>

<style scoped>
.skills-grid {
  column-count: 2;
  column-gap: 2rem;
}

.skill-category {
  break-inside: avoid;
  display: inline-block;
  width: 100%;
  margin-bottom: 1rem;
}

@media (max-width: 992px) {
  .skills-grid {
    column-count: 1;
  }
}
</style>
