<script setup lang="ts">
import { ref, computed } from "vue";

type CheckStatus = "pass" | "fail" | "na" | "null";
type ActiveTab = "vehicle" | "driver";

interface CheckItem {
  id: string;
  name: string;
  status: CheckStatus;
  details: string;
  photo: File | null;
}

interface vehicleCheckGroup {
  id: string;
  name: string;
  subItems: CheckItem[];
}

const activeTab = ref<ActiveTab>("vehicle");

const vehicleChecklist = ref<vehicleCheckGroup[]>([
  {
    id: "1",
    name: "ภายนอกรถ",
    subItems: [
      {
        id: "1.1",
        name: "ยางล้อทั้งหมด",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "1.2",
        name: "ห่วงยางล้อสำรอง",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "1.3",
        name: "สภาพล้อยาง",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "1.4",
        name: "ตราประทับและสภาพล้อม(รอยชนที่ร่องดอก)",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "1.5",
        name: "ยางล้อสำรอง",
        status: "null",
        details: "",
        photo: null,
      },
    ],
  },
  {
    id: "2",
    name: "ภายในรถทั้งหมด",
    subItems: [
      {
        id: "2.1",
        name: "ระดับน้ำมันเครื่องยนต์",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "2.2",
        name: "ระดับน้ำหล่อเครื่องยนต์",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "2.3",
        name: "ระดับน้ำมันเบรกหรือความดันลม",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "2.4",
        name: "ระดับน้ำมันเพาเวอร์",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "2.5",
        name: "ระดับน้ำมันเพลาหลัง",
        status: "null",
        details: "",
        photo: null,
      },
    ],
  },
  {
    id: "3",
    name: "ส่วนประกอบสำคัญที่มีผลต่อความปลอดภัย",
    subItems: [
      {
        id: "3.1",
        name: "เหยียบเบรคที่เหยียบมากกว่า 3 ครั้ง",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "3.2",
        name: "สิ่งบ่งชี้อันตราย",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "3.3",
        name: "สิ่งบ่งชี้ในแสดงผล",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "3.4",
        name: "สภาพของเครื่องกรอง",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "3.5",
        name: "สภาพของระบบกันคัดอากาศ",
        status: "null",
        details: "",
        photo: null,
      },
    ],
  },
  {
    id: "4",
    name: "เอกสารสำคัญและความรับผิดชอบของผู้ขับ",
    subItems: [
      {
        id: "4.1",
        name: "ตรวจเช็คใบขับขี่",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "4.2",
        name: "มีพนักงานขับรถ",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "4.3",
        name: "สิ่งของป้องกัน",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "4.4",
        name: "สภาพเครื่องดับเพลิง",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "4.5",
        name: "ผู้ให้เครื่องทำความเย็นทำงาน",
        status: "null",
        details: "",
        photo: null,
      },
    ],
  },
  {
    id: "5",
    name: "ภายในห้องโดยสารหรือห้องบรรทุกสินค้า",
    subItems: [
      {
        id: "5.1",
        name: "ผู้โดยสารทำอย่างไรดี",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "5.2",
        name: "โครงสร้างกันกระแทกวิธี",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "5.3",
        name: "ทางเข้าหรือทางออก",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "5.4",
        name: "ไฟฉุกเฉิน",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "5.5",
        name: "สภาพทางแย่แน่น",
        status: "null",
        details: "",
        photo: null,
      },
    ],
  },
  {
    id: "6",
    name: "ภายนอกสิ่งกล้ำกราหรือการใช้พาหนะ",
    subItems: [
      {
        id: "6.1",
        name: "ไฟหน้าสวิทซ์",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "6.2",
        name: "กันชนหลบหน้า/ข้าง",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "6.3",
        name: "ทางเข้าหรือออก",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "6.4",
        name: "สภาพแปลงหรือซิบต์",
        status: "null",
        details: "",
        photo: null,
      },
      {
        id: "6.5",
        name: "ผู้ประกอบการส่งผลทั้งหน้าที่กับสิ่ง",
        status: "null",
        details: "",
        photo: null,
      },
    ],
  },
]);

const driverChecklist = ref<CheckItem[]>([
  {
    id: "1",
    name: "สุขภาพร่างกายโดยทั่วไป",
    status: "null",
    details: "",
    photo: null,
  },
  {
    id: "2",
    name: "อาการเมาสุรา/ยาเสพติด",
    status: "null",
    details: "",
    photo: null,
  },
  {
    id: "3",
    name: "ระดับความง่วงนอน",
    status: "null",
    details: "",
    photo: null,
  },
  {
    id: "4",
    name: "ความพร้อมทางอารมณ์/จิตใจ",
    status: "null",
    details: "",
    photo: null,
  },
  {
    id: "5",
    name: "ใบอนุญาตขับรถ",
    status: "null",
    details: "",
    photo: null,
  },
  {
    id: "6",
    name: "เครื่องแบบและอุปกรณ์ป้องกัน",
    status: "null",
    details: "",
    photo: null,
  },
]);

const calculateStatus = (items: CheckItem[]) => {
  const total = items.length;
  const pass = items.filter((item) => item.status === "pass").length;
  const fail = items.filter((item) => item.status === "fail").length;
  const na = items.filter((item) => item.status === "na").length;
  const checked = pass + fail + na;
  return { total, pass, fail, na, checked };
};

const vehicleStats = computed(() => {
  const allSubitems = vehicleChecklist.value.flatMap((group) => group.subItems);
  return calculateStatus(allSubitems);
});

const driverStats = computed(() => {
  return calculateStatus(driverChecklist.value);
});

function handleFileUpload(event: Event, item: CheckItem) {
  const target = event.target as HTMLInputElement;
  if (target.files && target.files[0]) {
    item.photo = target.files[0];
  }
}
</script>

<template>
  <div>
    <h5>ข้อมูลการตรวจสอบ</h5>
    <div class="row">
      <div class="col">
        <label for="vehicleRegistration">ทะเบียนรถ</label>
        <input
          type="text"
          class="form-control"
          id="vehicleRegistration"
          placeholder="กรอกทะเบียนรถ เช่น 71-5678"
        />
      </div>
      <div class="col">
        <label for="staffName">ชื่อพนักงานขับรถ</label>
        <input
          type="text"
          class="form-control"
          id="staffName"
          placeholder="กรอกชื่อ-นามสกุล"
        />
      </div>
    </div>
    <div class="row">
      <div class="col">
        <label for="inspectionLocation">สถานที่ตรวจสอบ</label>
        <input
          type="text"
          class="form-control"
          id="inspectionLocation"
          placeholder="ตำแหน่ง GPS"
        />
        <div class="btn btn-light">GPS</div>
      </div>
      <div class="col">
        <label for="inspectionDate">วันที่-เวลาตรวจสอบ</label>
        <input type="datetime-local" class="form-control" id="inspectionDate" />
      </div>
    </div>

    <div class="">
      <label for="inspectType">ประเภทการตรวจสอบ</label>
      <div class="container bg-secondary p-1 rounded-pill row">
        <ul
          class="nav nav-pills w-100 justify-content-between"
          id="inspectType"
          role="tablist"
        >
          <li class="nav-item col" role="presentation">
            <button
              class="nav-link rounded-pill w-100"
              :class="{ active: activeTab === 'vehicle' }"
              id="vehicle-check-tab"
              data-bs-toggle="tab"
              data-bs-target="#vehicle-check-pane"
              type="button"
              role="tab"
              aria-controls="vehicle-check-pane"
              aria-selected="true"
              @click="activeTab = 'vehicle'"
            >
              ตรวจสอบรถ
            </button>
          </li>
          <li class="nav-item col" role="presentation">
            <button
              class="nav-link rounded-pill w-100"
              :class="{ active: activeTab === 'driver' }"
              id="driver-check-tab"
              data-bs-toggle="tab"
              data-bs-target="#driver-check-pane"
              type="button"
              role="tab"
              aria-controls="driver-check-pane"
              aria-selected="false"
              @click="activeTab = 'driver'"
            >
              ตรวจสอบคนขับ
            </button>
          </li>
        </ul>
      </div>

      <div class="row w-100">
        <template v-if="activeTab === 'vehicle'">
          <div class="col w-100">
            <div class="">ความคืบหน้า</div>
            <div class="">
              ตรวจสอบแล้ว {{ vehicleStats.checked }}/{{ vehicleStats.total }}
              รายการ
            </div>
          </div>

          <div
            class="col d-flex w-100 justify-content-end align-item-center gap-3"
          >
            <div class="">ผ่าน: {{ vehicleStats.pass }}</div>
            <div class="">ไม่ผ่าน: {{ vehicleStats.fail }}</div>
            <div class="">N/A: {{ vehicleStats.na }}</div>
          </div>
        </template>

        <template v-if="activeTab === 'driver'">
          <div class="col w-100">
            <div class="">ความคืบหน้า</div>
            <div class="">
              ตรวจสอบแล้ว {{ driverStats.checked }}/{{ driverStats.total }}
              รายการ
            </div>
          </div>

          <div
            class="col d-flex w-100 justify-content-end align-item-center gap-3"
          >
            <div class="">ผ่าน: {{ driverStats.pass }}</div>
            <div class="">ไม่ผ่าน: {{ driverStats.fail }}</div>
            <div class="">N/A: {{ driverStats.na }}</div>
          </div>
        </template>
      </div>

      <div class="tab-content" id="myTabContent">
        <div
          class="tab-pane fade"
          :class="{ 'show active': activeTab === 'vehicle' }"
          id="vehicle-check-pane"
          role="tabpanel"
          aria-labelledby="vehicle-check-tab"
          tabindex="0"
        >
          <div class="mb-4" v-for="group in vehicleChecklist" :key="group.id">
            <h4
              class="fw-bold bg-light p-3 mb-0 border border-bottom-0 rounded-top"
            >
              {{ group.id }}. {{ group.name }}
            </h4>

            <ul class="list-group rounded-0 rounded-bottom">
              <li
                class="list-group-item"
                v-for="item in group.subItems"
                :key="item.id"
              >
                <div class="row align-items-center">
                  <div class="col-md-5">
                    {{ item.name }}
                    <div class="​​text-muted small">รหัส: {{ item.id }}</div>
                  </div>

                  <div class="col-md-7">
                    <div class="btn-group w-100" role="group">
                      <input
                        type="radio"
                        class="btn-check"
                        :name="item.id"
                        :id="item.id + '-pass'"
                        v-model="item.status"
                        value="pass"
                      />
                      <label
                        class="btn btn-outline-success"
                        :for="item.id + '-pass'"
                        >ผ่าน</label
                      >

                      <input
                        type="radio"
                        class="btn-check"
                        :name="item.id"
                        :id="item.id + '-fail'"
                        v-model="item.status"
                        value="fail"
                      />
                      <label
                        class="btn btn-outline-danger"
                        :for="item.id + '-fail'"
                        >ไม่ผ่าน</label
                      >

                      <input
                        type="radio"
                        class="btn-check"
                        :name="item.id"
                        :id="item.id + '-na'"
                        v-model="item.status"
                        value="na"
                      />
                      <label
                        class="btn btn-outline-secondary"
                        :for="item.id + '-na'"
                        >N/A</label
                      >
                    </div>
                  </div>
                </div>

                <div
                  v-if="item.status === 'fail'"
                  class="mt-3 p-3 bg-light-subtle border rounded"
                >
                  <label :for="item.id + '-details'" class="form-label"
                    >หมายเหตุ (กรณีไม่ผ่าน)</label
                  >
                  <textarea
                    class="form-control mb-2"
                    :id="item.id + '-details'"
                    rows="2"
                    v-model="item.details"
                    placeholder="หัวข้อรายการผิด"
                  ></textarea>
                  <label
                    :for="item.id + '-photo'"
                    class="btn btn-outline-primary btn-sm"
                    >แนบรูปภาพ</label
                  >
                  <input
                    class="form-control d-none"
                    type="file"
                    :id="item.id + '-photo'"
                    accept="image/*"
                    @change="handleFileUpload($event, item)"
                  />
                </div>
              </li>
            </ul>
          </div>
        </div>

        <div
          class="tab-pane fade"
          :class="{ 'show active': activeTab === 'driver' }"
          id="driver-check-pane"
          role="tabpanel"
          aria-labelledby="driver-check-tab"
          tabindex="0"
        >
          <ul class="list-group">
            <li
              class="list-group-item"
              v-for="item in driverChecklist"
              :key="item.id"
            >
              <div class="row align-items-center">
                <div class="col-md-5">{{ item.name }}</div>
                <div class="col-md-7">
                  <div class="btn-group w-100" role="group">
                    <input
                      type="radio"
                      class="btn-check"
                      :name="item.id"
                      :id="item.id + '-pass'"
                      v-model="item.status"
                      value="pass"
                    />
                    <label
                      class="btn btn-outline-success"
                      :for="item.id + '-pass'"
                      >ผ่าน</label
                    >

                    <input
                      type="radio"
                      class="btn-check"
                      :name="item.id"
                      :id="item.id + '-fail'"
                      v-model="item.status"
                      value="fail"
                    />
                    <label
                      class="btn btn-outline-danger"
                      :for="item.id + '-fail'"
                      >ไม่ผ่าน</label
                    >

                    <input
                      type="radio"
                      class="btn-check"
                      :name="item.id"
                      :id="item.id + '-na'"
                      v-model="item.status"
                      value="na"
                    />
                    <label
                      class="btn btn-outline-secondary"
                      :for="item.id + '-na'"
                      >N/A</label
                    >
                  </div>
                </div>
              </div>

              <div
                v-if="item.status === 'fail'"
                class="mt-3 p-3 bg-light-subtle border rounded"
              >
                <label :for="item.id + '-details'" class="form-label"
                  >หมายเหตุ (กรณีไม่ผ่าน)</label
                >
                <textarea
                  class="form-control mb-2"
                  :id="item.id + '-details'"
                  rows="2"
                  v-model="item.details"
                  placeholder="หัวข้อรายการผิด"
                ></textarea>
                <label
                  :for="item.id + '-photo'"
                  class="btn btn-outline-primary btn-sm"
                  >แนบรูปภาพ</label
                >
                <input
                  class="form-control d-none"
                  type="file"
                  :id="item.id + '-photo'"
                  accept="image/*"
                  @change="handleFileUpload($event, item)"
                />
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>
