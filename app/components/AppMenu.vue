<script setup lang="ts">
const navLinks = [
  {
    name: "Dashboard",
    path: "/",
  },
  {
    name: "สร้างการตรวจสอบ (Roll Call)",
    path: "/roll-call",
  },
  {
    name: "รายการตรวจสอบรถ",
    path: "/vehicle-checklist",
  },
  {
    name: "รายการตรวจสอบคนขับ",
    path: "/driver-checklist",
  },
  {
    name: "ตรวจสอบการรัดตรึงสินค้า",
    path: "/product-fastening-checklist",
  },
  {
    name: "Log Book (6 เดือน)",
    path: "/log-book",
  },
  {
    name: "รายงานอุบัติเหตุ",
    path: "/accident-report",
  },
  {
    name: "สถิติคนขับ",
    path: "/driver-static",
  },
  {
    name: "บันทึกย้อนหลัง",
    path: "/retrospective",
  },
];
</script>

<template>
  <div class="container-fluid d-flex flex-column h-100 py-3">
    <div class="logo px-2">
      <h1>TSM</h1>
      <p>transport safty manager</p>
    </div>

    <hr />

    <ul class="nav nav-pills flex-column flex-grow-1" style="overflow-y: auto">
      <li v-for="link in navLinks" :key="link.path" class="nav-item">
        <NuxtLink :to="link.path" class="nav-link">{{ link.name }}</NuxtLink>
      </li>
    </ul>

    <hr />
    <div class="account row align-items-center px-2">
      <div class="profile col-4">
        <div
          class="rounded-circle d-flex align-items-center justify-content-center"
          style="width: 50px; height: 50px; font-weight: bold; color: #155dfc"
        >
          A
        </div>
      </div>
      <div class="col-8">
        <div class="username">Admin_vcb01</div>
        <div class="role">Safety Manager</div>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.container-fluid {
  background-color: #155dfc;
  color: #fff;
}

hr {
  color: #fff;
  border-top: 1px solid #fff;
  opacity: 0.5;
}

.logo h1 {
  font-weight: bold;
  margin-bottom: 0;
  color: #fff;
}
.logo p {
  font-size: 0.8rem;
  margin-bottom: 0.5rem;
  color: #eee;
}

.nav-link {
  color: #fff;
  padding: 0.5rem 1rem;
}

.nav-link.active {
  background-color: #1447e6;
  color: #fff;
  font-weight: bold;
}

.nav-link:hover:not(.active) {
  background-color: rgba(255, 255, 255, 0.1); /* เพิ่ม hover effect */
}

.username {
  font-weight: bold;
  font-size: 0.9rem;
}
.role {
  font-size: 0.8rem;
  color: #eee;
}
</style>
