<template>
  <div class="analytics-container">
    <!-- Header Section -->
  <div class="top-container">
      <div class="header-content">
        <div class="title-section">
          <i class="fas fa-chart-bar"></i>
          <h1>Accomplishment Report</h1>
    </div>
  </div>
    </div>

    <!-- Report Controls -->
    <div class="controls-container">
      <div class="year-filter">
        <label for="year">Select Year:</label>
        <select v-model="selectedYear" @change="filterByYear" class="year-select">
      <option v-for="year in availableYears" :key="year" :value="year">{{ year }}</option>
    </select>
      </div>
      <button @click="exportToPDF" class="export-button">
        <i class="fas fa-file-pdf"></i>
        Generate Accomplishment
      </button>
    </div>

    <!-- Statistics Cards -->
    <div class="stats-grid">
      <!-- All stat cards removed as requested -->
    </div>

    <!-- Charts Grid -->
    <div class="charts-container">
      <div class="chart-row">
        <div class="chart-card">
          <h3>Sex Distribution</h3>
          <canvas id="sexDistributionChart"></canvas>
        </div>
        <div class="chart-card">
          <h3>Age Group Distribution</h3>
          <canvas id="ageGroupChart"></canvas>
        </div>
        <div class="chart-card">
          <h3>Exposure Category</h3>
          <canvas id="exposureCategoryChart"></canvas>
        </div>
      </div>
    </div>

    <!-- Table Section -->
    <div class="table-container">
      <div class="table-wrapper">
    <table ref="table" class="styled-table">
      <thead>
        <tr>
          <th rowspan="2">No.</th>
          <th>Province/City<br/>Municipalities</th>
          <th colspan="2">Sex</th>
          <th colspan="2">Age</th>
          <th colspan="3">AB Category</th>
          <th>Booster Dose</th>
          <th colspan="3">Biting Animal</th>
          <th colspan="2">Wash</th>
          <th>Total</th>
        </tr>
        <tr>
          <th>Barangay</th>
          <th>Male</th>
          <th>Female</th>
          <th>&lt;15</th>
          <th>&gt;15</th>
          <th>Cat I</th>
          <th>Cat II</th>
          <th>Cat III</th>
          <th>No.</th>
          <th>Dog</th>
          <th>Cat</th>
          <th>Others</th>
          <th>Yes</th>
          <th>No</th>
          <th>No.</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(row, index) in tableData" :key="row.expplace" class="table-row">
          <td>{{ index + 1 }}</td>
          <td>{{ row.expplace }}</td>
          <td @click="fetchGender(row.expplace, 'male')">{{ row.male_count }}</td>
          <td @click="fetchGender(row.expplace, 'female')">{{ row.female_count }}</td>
          <td @click="fetchAge(row.expplace, 'under_15')">{{ row.age_under_15_count }}</td>
          <td @click="fetchAge(row.expplace, '15_and_above')">{{ row.age_15_and_above_count }}</td>
          <td @click="fetchRecords(row.expplace, 1)">{{ row.expcateg_1_count }}</td>
          <td @click="fetchRecords(row.expplace, 2)">{{ row.expcateg_2_count }}</td>
          <td @click="fetchRecords(row.expplace, 3)">{{ row.expcateg_3_count }}</td>
          <td @click="fetchBoosters(row.expplace, 1)">{{ row.booster_count }}</td>
          <td @click="fetchAnimals(row.expplace, 'Dog')">{{ row.expsource_dog_count }}</td>
          <td @click="fetchAnimals(row.expplace, 'Cat')">{{ row.expsource_cat_count }}</td>
          <td @click="fetchAnimals(row.expplace, 'Others')">{{ row.expsource_others_count }}</td>
          <td @click="fetchWash(row.expplace, 1)">{{ row.wash_1_count }}</td>
          <td @click="fetchWash(row.expplace, 0)">{{ row.wash_0_count }}</td>
              <td class="total-column">{{ row.total_records }}</td>
        </tr>
      </tbody>
      <tfoot>
        <tr class="total-row">
          <td></td>
          <td>TOTAL</td>
          <td>{{ total.male }}</td>
          <td>{{ total.female }}</td>
          <td>{{ total.age_under_15 }}</td>
          <td>{{ total.age_15_and_above }}</td>
          <td>{{ total.expcateg_1 }}</td>
          <td>{{ total.expcateg_2 }}</td>
          <td>{{ total.expcateg_3 }}</td>
          <td>{{ total.booster }}</td>
          <td>{{ total.expsource_dog }}</td>
          <td>{{ total.expsource_cat }}</td>
          <td>{{ total.expsource_others }}</td>
          <td>{{ total.wash_1 }}</td>
          <td>{{ total.wash_0 }}</td>
          <td>{{ total.total_records }}</td>
        </tr>
      </tfoot>
    </table>
      </div>
  </div>

  <!-- Modal: Gender -->
<div v-if="showGenderModal" class="modal-overlay">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Records for {{ selectedExpPlace }} - Sex: {{ selectedGender }}</h2>
      <button class="close-button" @click="showGenderModal = false">
        <i class="fas fa-times"></i>
      </button>
    </div>
    <div class="modal-body">
      <table class="modal-table">
        <thead>
          <tr>
            <th>No.</th>
            <th>Name</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(record, index) in fetchedGender" :key="index">
            <td>{{ index + 1 }}</td>
            <td>{{ record.fname }}</td>
            <td>{{ record.lname }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- Modal: Age -->
<div v-if="showAgeModal" class="modal-overlay">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Records for {{ selectedExpPlace }} - Age Group</h2>
      <button class="close-button" @click="showAgeModal = false">
        <i class="fas fa-times"></i>
      </button>
    </div>
    <div class="modal-body">
      <table class="modal-table">
        <thead>
          <tr>
            <th>No.</th>
            <th>Name</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(record, index) in fetchedAge" :key="index">
            <td>{{ index + 1 }}</td>
            <td>{{ record.fname }}</td>
            <td>{{ record.lname }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- Modal: Category -->
<div v-if="showModal" class="modal-overlay">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Records for {{ selectedExpPlace }} - Category: {{ selectedExpCateg }}</h2>
      <button class="close-button" @click="showModal = false">
        <i class="fas fa-times"></i>
      </button>
    </div>
    <div class="modal-body">
      <table class="modal-table">
        <thead>
          <tr>
            <th>No.</th>
            <th>Name</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(record, index) in fetchedRecords" :key="index">
            <td>{{ index + 1 }}</td>
            <td>{{ record.fname }}</td>
            <td>{{ record.lname }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- Modal: Boosters -->
<div v-if="showBoostModal" class="modal-overlay">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Records for {{ selectedExpPlace }} - Boosters</h2>
      <button class="close-button" @click="showBoostModal = false">
        <i class="fas fa-times"></i>
      </button>
    </div>
    <div class="modal-body">
      <table class="modal-table">
        <thead>
          <tr>
            <th>No.</th>
            <th>Name</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(record, index) in fetchedBoosters" :key="index">
            <td>{{ index + 1 }}</td>
            <td>{{ record.fname }}</td>
            <td>{{ record.lname }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- Modal: Animal -->
<div v-if="showAnimalModal" class="modal-overlay">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Records for {{ selectedExpPlace }} - Biting Animal: {{ selectedAnimal }}</h2>
      <button class="close-button" @click="showAnimalModal = false">
        <i class="fas fa-times"></i>
      </button>
    </div>
    <div class="modal-body">
      <table class="modal-table">
        <thead>
          <tr>
            <th>No.</th>
            <th>Name</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(record, index) in fetchedAnimals" :key="index">
            <td>{{ index + 1 }}</td>
            <td>{{ record.fname }}</td>
            <td>{{ record.lname }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>

<!-- Modal: Wash -->
<div v-if="showWashModal" class="modal-overlay">
  <div class="modal-content">
    <div class="modal-header">
      <h2>Records for {{ selectedExpPlace }} - Wound Washed</h2>
      <button class="close-button" @click="showWashModal = false">
        <i class="fas fa-times"></i>
      </button>
    </div>
    <div class="modal-body">
      <table class="modal-table">
        <thead>
          <tr>
            <th>No.</th>
            <th>Name</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(record, index) in fetchedWash" :key="index">
            <td>{{ index + 1 }}</td>
            <td>{{ record.fname }}</td>
            <td>{{ record.lname }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>
</div>
</template>

<script>
import { nextTick } from 'vue';
import html2canvas from 'html2canvas';
import { jsPDF } from 'jspdf';
import Chart from 'chart.js/auto';
import axios from 'axios';

export default {
  data() {
    return {
      tableData: [],
      total: {
        male: 0,
        female: 0,
        age_under_15: 0,
        age_15_and_above: 0,
        expcateg_1: 0,
        expcateg_2: 0,
        expcateg_3: 0,
        booster: 0,
        expsource_dog: 0,
        expsource_cat: 0,
        expsource_others: 0,
        wash_0: 0,
        wash_1: 0,
        total_records: 0
      },
      selectedYear: '', 
      availableYears: [],
      showModal: false,
      showBoostModal: false,
      showAnimalModal: false,
      showWashModal: false,
      showGenderModal: false,
      showAgeModal: false,
      currentPage: 1,
      itemsPerPage: 5,
      searchQuery: "",
      selectedExpPlace: '',
      selectedExpCateg: '',
      selectedBooster: '',
      selectedAnimal: '',
      selectedWash: '',
      selectedGender: '',
      selectedAge: '',
      fetchedRecords: [],
      fetchedBoosters: [],
      fetchedAnimals: [],
      fetchedWash: [],
      fetchedGender: [],
      fetchedAge: [],
      numberedStopped: false,
      logoHealthImg: null,
      gapoLogoImg: null,
    };
  },
  computed: {
    totalPages() {
    return Math.ceil(this.selectedRow.people.length / this.itemsPerPage);
    },
    paginatedPeople() {
    const start = (this.currentPage - 1) * this.itemsPerPage;
    const end = start + this.itemsPerPage;
    return this.selectedRow.people.slice(start, end);
    }
  },
  mounted() {
    this.fetchVaccinationReport();
    this.preloadImages();
  },
  methods: {
    preloadImages() {
    // Create and load left logo
    const leftLogo = new Image();
    leftLogo.src = require('@/assets/Logo-Health.png');
    leftLogo.onload = () => { this.logoHealthImg = leftLogo };

    // Create and load right logo
    const rightLogo = new Image();
    rightLogo.src = require('@/assets/GapoLogo.png');
    rightLogo.onload = () => { this.gapoLogoImg = rightLogo };
  },
    async fetchRecords(expplace, expcateg) {
      this.selectedExpPlace = expplace;
      this.selectedExpCateg = expcateg;
      try {
        const response = await axios.get(`http://127.0.0.1:8000/api/vaccination-report/filtered?expplace=${expplace}&expcateg=${expcateg}`);
        this.fetchedRecords = await Promise.all(response.data.map(async (record) => {
          const userResponse = await axios.get(`http://127.0.0.1:8000/api/user/${record.user_id}`);
          return {
            ...record,
            lname: userResponse.data.lname,
            fname: userResponse.data.fname,
            mname: userResponse.data.mname,
          };
        }));
        this.showModal = true;
      } catch (error) {
        console.error('Error fetching records:', error);
      }
    },
    async fetchBoosters(expplace, booster) {
      this.selectedExpPlace = expplace;
      this.selectedBooster = booster;
      try {
        const response = await axios.get(`http://127.0.0.1:8000/api/vaccination-report/filtered?expplace=${expplace}&booster=${booster}`);
        this.fetchedBoosters = await Promise.all(response.data.map(async (record) => {
          const userResponse = await axios.get(`http://127.0.0.1:8000/api/user/${record.user_id}`);
          return {
            ...record,
            lname: userResponse.data.lname,
            fname: userResponse.data.fname,
            mname: userResponse.data.mname,
          };
        }));
        this.showBoostModal = true;
      } catch (error) {
        console.error('Error fetching records:', error);
      }
    },
    async fetchAnimals(expplace, expsource) {
      this.selectedExpPlace = expplace;
      this.selectedAnimal = expsource;
      try {
        const response = await axios.get(`http://127.0.0.1:8000/api/vaccination-report/filtered?expplace=${expplace}&expsource=${expsource}`);
        this.fetchedAnimals = await Promise.all(response.data.map(async (record) => {
          const userResponse = await axios.get(`http://127.0.0.1:8000/api/user/${record.user_id}`);
          return {
            ...record,
            lname: userResponse.data.lname,
            fname: userResponse.data.fname,
            mname: userResponse.data.mname,
          };
        }));
        this.showAnimalModal = true;
      } catch (error) {
        console.error('Error fetching records:', error);
      }
    },
    async fetchWash(expplace, wash) {
      this.selectedExpPlace = expplace;
      this.selectedWash = wash;
      try {
        const response = await axios.get(`http://127.0.0.1:8000/api/vaccination-report/filtered?expplace=${expplace}&wash=${wash}`);
        this.fetchedWash = await Promise.all(response.data.map(async (record) => {
          const userResponse = await axios.get(`http://127.0.0.1:8000/api/user/${record.user_id}`);
          return {
            ...record,
            lname: userResponse.data.lname,
            fname: userResponse.data.fname,
            mname: userResponse.data.mname,
          };
        }));
        this.showWashModal = true;
      } catch (error) {
        console.error('Error fetching records:', error);
      }
    },
    async fetchGender(expplace, sex) {
      this.selectedExpPlace = expplace;
      this.selectedGender = sex;
      try {
        const response = await axios.get(`http://127.0.0.1:8000/api/vaccination-report/filtered?expplace=${expplace}&sex=${sex}`);
        const records = Object.values(response.data);
        this.fetchedGender = await Promise.all(records.map(async (record) => {
        const userResponse = await axios.get(`http://127.0.0.1:8000/api/user/${record.user_id}`);
        return {
          ...record,
          lname: userResponse.data.lname,
          fname: userResponse.data.fname,
          mname: userResponse.data.mname,
        };
      }));
        this.showGenderModal = true;
      } catch (error) {
        console.error('Error fetching records:', error);
      }
    },
    async fetchAge(expplace, age_group) {
      this.selectedExpPlace = expplace;
      this.selectedAge = age_group;
      try {
        const response = await axios.get(`http://127.0.0.1:8000/api/vaccination-report/filtered?expplace=${expplace}&age_group=${age_group}`);
        const records = Object.values(response.data);
        this.fetchedAge = await Promise.all(records.map(async (record) => {
        const userResponse = await axios.get(`http://127.0.0.1:8000/api/user/${record.user_id}`);
        return {
          ...record,
          lname: userResponse.data.lname,
          fname: userResponse.data.fname,
          mname: userResponse.data.mname,
        };
      }));
        this.showAgeModal = true;
      } catch (error) {
        console.error('Error fetching records:', error);
      }
    },
    prevPage() {
      if (this.currentPage > 1) {
        this.currentPage--;
      }
    },
      nextPage() {
      if (this.currentPage < this.totalPages) {
        this.currentPage++;
      }
    },
    showDetails(row) {
      this.selectedRow = row;
      this.showModal = true;
    },
    async fetchVaccinationReport() {
      try {
        const response = await axios.get('http://127.0.0.1:8000/api/vaccination-report');
        this.tableData = response.data; 
        this.extractYears();
        this.setDefaultYear();
        this.filterByYear();
        this.computeTotals(); 
        this.createSexDistributionChart();
        this.createAgeGroupChart();
        this.createExposureCategoryChart();
      } catch (error) {
        console.error('Error fetching data:', error);
      }
    },
    extractYears() {
      // Extract unique years excluding null and store them in availableYears
      const years = this.tableData
        .map(record => record.year)
        .filter(year => year !== null);
      this.availableYears = [...new Set(years)];  // Remove duplicates
    },
    setDefaultYear() {
      // Set selectedYear to the latest year in the availableYears array
      if (this.availableYears.length > 0) {
        this.selectedYear = Math.max(...this.availableYears);
      } else {
        this.selectedYear = 'all';  // Fallback if there are no years
      }
    },
    filterByYear() {
      if (this.selectedYear === 'all') {
        // When 'all' is selected, display all records
        this.tableData.forEach(record => {
          if (record.year === null) {
            record.year = 0;
            record.total_records = 0;
            record.male_count = 0;
            record.female_count = 0;
            record.age_under_15_count = 0;
            record.age_15_and_above_count = 0;
            record.expcateg_1_count = 0;
            record.expcateg_2_count = 0;
            record.expcateg_3_count = 0;
            record.booster_count = 0;
            record.expsource_cat_count = 0;
            record.expsource_dog_count = 0;
            record.expsource_others_count = 0;
            record.wash_0_count = 0;
            record.wash_1_count = 0;
          }
        });
        return;
      }

      this.tableData.forEach(record => {
        if (record.year !== this.selectedYear) {
          record.total_records = 0;
          record.male_count = 0;
          record.female_count = 0;
          record.age_under_15_count = 0;
          record.age_15_and_above_count = 0;
          record.expcateg_1_count = 0;
          record.expcateg_2_count = 0;
          record.expcateg_3_count = 0;
          record.booster_count = 0;
          record.expsource_cat_count = 0;
          record.expsource_dog_count = 0;
          record.expsource_others_count = 0;
          record.wash_0_count = 0;
          record.wash_1_count = 0;
        }
      });
    },
    computeTotals() {
      this.total = { 
        male: 0,
        female: 0,
        age_under_15: 0,
        age_15_and_above: 0,
        expcateg_1: 0,
        expcateg_2: 0,
        expcateg_3: 0,
        booster: 0,
        expsource_dog: 0,
        expsource_cat: 0,
        expsource_others: 0,
        wash_0: 0,
        wash_1: 0,
        total_records: 0
      };

      this.tableData.forEach(row => {
        this.total.male += row.male_count;
        this.total.female += row.female_count;
        this.total.age_under_15 += row.age_under_15_count;
        this.total.age_15_and_above += row.age_15_and_above_count;
        this.total.expcateg_1 += row.expcateg_1_count;
        this.total.expcateg_2 += row.expcateg_2_count;
        this.total.expcateg_3 += row.expcateg_3_count;
        this.total.booster += row.booster_count;
        this.total.expsource_dog += row.expsource_dog_count;
        this.total.expsource_cat += row.expsource_cat_count;
        this.total.expsource_others += row.expsource_others_count;
        this.total.wash_0 += row.wash_0_count;
        this.total.wash_1 += row.wash_1_count;
        this.total.total_records += row.total_records;
      });
    },
    exportToPDF() {
      nextTick(() => {
        const pdf = new jsPDF();
        // const pdf = new jsPDF('l', 'mm', 'a4');
        const pageWidth = pdf.internal.pageSize.getWidth();
        const table = this.$refs.table;

        if (!table) {
          console.error("Table reference not found.");
          return;
        }

        if (this.logoHealthImg) {
      pdf.addImage(this.logoHealthImg, 'PNG', 10, 10, 30, 30); // Left logo
    }
    if (this.gapoLogoImg) {
      pdf.addImage(this.gapoLogoImg, 'PNG', pageWidth - 40, 10, 30, 30); // Right logo
    }

        pdf.setFontSize(8);
        pdf.text('Department of Health - Center for Health Development', pdf.internal.pageSize.width / 2, 20, null, null, 'center');
        pdf.text('Olongapo ABTC Accomplishment Report', pdf.internal.pageSize.width / 2, 25, null, null, 'center');
        pdf.text('2025', pdf.internal.pageSize.width / 2, 30, null, null, 'center');

        pdf.setFontSize(8);
        pdf.text('Reporting Unit: Olongapo City Animal Bite Treatment Center', 10, 50);

        html2canvas(table).then(canvas => {
          const imgData = canvas.toDataURL('image/png');
          const imgWidth = 190; 
          const pageHeight = pdf.internal.pageSize.height;
          const imgHeight = (canvas.height * imgWidth) / canvas.width;
          const heightLeft = imgHeight;

          let position = 60;

          pdf.addImage(imgData, 'PNG', 10, position, imgWidth, imgHeight);
          position += heightLeft;

          while (heightLeft >= pageHeight) {
            position = heightLeft - pageHeight;
            pdf.addPage();
            pdf.addImage(imgData, 'PNG', 10, position, imgWidth, imgHeight);
          }

          pdf.save('Accomplishment Report.pdf');
        });
      });
    },

    createSexDistributionChart() {
      const ctx = document.getElementById('sexDistributionChart').getContext('2d');
      new Chart(ctx, {
        type: 'pie',
        data: {
          labels: ['Male', 'Female'],
          datasets: [
            {
              label: 'Patients',
              data: [this.total.male, this.total.female],
              backgroundColor: ['#36A2EB', '#FF6384']
            }
          ]
        },
        options: {
          responsive: true,
          plugins: {
            legend: {
              position: 'top'
            }
          }
        }
      });
    },

    createAgeGroupChart() {
      const ctx = document.getElementById('ageGroupChart').getContext('2d');
      new Chart(ctx, {
        type: 'pie',
        data: {
          labels: ['Under 15', 'Over 15'],
          datasets: [
            {
              label: 'Patients',
              data: [this.total.age_under_15, this.total.age_15_and_above],
              backgroundColor: ['#FFCE56', '#FF6384']
            }
          ]
        },
        options: {
          responsive: true,
          plugins: {
            legend: {
              position: 'top'
            }
          }
        }
      });
    },

    createExposureCategoryChart() {
      const ctx = document.getElementById('exposureCategoryChart').getContext('2d');
      new Chart(ctx, {
        type: 'pie',
        data: {
          labels: ['Cat I', 'Cat II', 'Cat III'],
          datasets: [
            {
              label: 'Patients',
              data: [this.total.expcateg_1, this.total.expcateg_2, this.total.expcateg_3],
              backgroundColor: ['#4BC0C0', '#36A2EB', '#FFCE56']
            }
          ]
        },
        options: {
          responsive: true,
          plugins: {
            legend: {
              position: 'top'
            }
          }
        }
      });
    },
  }
};
</script>

<style scoped>
.analytics-container {
  padding: 2rem;
  background-color: #f8f9fa;
  min-height: 100vh;
}

.top-container {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
  padding: 1.5rem 2rem;
  border-radius: 12px;
  margin-bottom: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.title-section {
  display: flex;
  align-items: center;
  gap: 1rem;
  color: white;
}

.title-section i {
  font-size: 2.5rem;
}

.title-section h1 {
  margin: 0;
  font-size: 2rem;
  font-weight: 600;
  font-family: 'Quicksand', sans-serif;
}

.controls-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  gap: 1rem;
}

.year-filter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.year-filter label {
  font-weight: 600;
  color: #333;
}

.year-select {
  padding: 0.5rem 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  min-width: 150px;
  height: 42px;
}

.export-button {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background-color: #169d53;
  color: white;
  border: none;
  padding: 0 1.5rem;
  height: 42px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.export-button:hover {
  background-color: #0f6c44;
  transform: translateY(-1px);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.stat-icon {
  width: 48px;
  height: 48px;
  background: #e8f5e9;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-icon i {
  font-size: 1.5rem;
  color: #169d53;
}

.stat-info h3 {
  margin: 0;
  font-size: 0.9rem;
  color: #666;
  font-weight: 600;
}

.stat-info p {
  margin: 0.25rem 0 0;
  font-size: 1.5rem;
  font-weight: 700;
  color: #333;
}

.charts-container {
  margin-bottom: 2rem;
}

.chart-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
}

.chart-card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.chart-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.chart-card h3 {
  margin: 0 0 1rem;
  font-size: 1.1rem;
  color: #333;
  font-weight: 600;
}

.table-container {
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  overflow: hidden;
  height: 550px;
  margin-top: 2rem;
}

.table-wrapper {
  overflow: auto;
  height: 100%;
}

.styled-table {
  width: 100%;
  border-collapse: collapse;
  font-family: Arial, sans-serif;
  box-shadow: 0 2px 15px rgba(0, 0, 0, 0.1);
}

.styled-table thead {
  position: sticky;
  top: 0;
  z-index: 1;
}

.styled-table thead tr:first-child th {
  background-color: #007BFF;
  color: white;
  font-weight: 600;
  padding: 1rem;
  text-align: center;
  font-size: 0.9rem;
  white-space: nowrap;
  border: 1px solid #ccc;
}

.styled-table thead tr:last-child th {
  background-color: #007BFF;
  color: white;
  font-weight: 600;
  padding: 1rem;
  text-align: center;
  font-size: 0.9rem;
  white-space: nowrap;
  border: 1px solid #ccc;
}

.styled-table td {
  padding: 0.75rem 1rem;
  text-align: center;
  font-size: 0.9rem;
  border: 1px solid #ccc;
}

.table-row:hover {
  background-color: #f1f1f1;
}

.total-column {
  background-color: #ffeb3b;
  font-weight: 600;
}

.total-row {
  background-color: #ffeb3b;
  font-weight: bold;
}

.total-row td {
  border: 1px solid #ccc;
  border-top: 2px solid #169d53;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 12px;
  width: 90%;
  max-width: 800px;
  max-height: 90vh;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid #e0e0e0;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.25rem;
  color: #333;
}

.close-button {
  background: none;
  border: none;
  font-size: 1.25rem;
  color: #666;
  cursor: pointer;
  padding: 0.5rem;
  transition: color 0.3s ease;
}

.close-button:hover {
  color: #333;
}

.modal-body {
  padding: 1.5rem;
  overflow: auto;
  max-height: calc(90vh - 100px);
}

.modal-table {
  width: 100%;
  border-collapse: collapse;
}

.modal-table th {
  background: #f8f9fa;
  padding: 0.75rem;
  text-align: left;
  font-weight: 600;
  color: #333;
  border-bottom: 2px solid #e0e0e0;
}

.modal-table td {
  padding: 0.75rem;
  border-bottom: 1px solid #e0e0e0;
}

@media (max-width: 768px) {
  .analytics-container {
    padding: 1rem;
}

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .chart-row {
    grid-template-columns: 1fr;
  }

  .controls-container {
    flex-direction: column;
    align-items: stretch;
  }

  .year-filter {
  width: 100%;
  }

  .export-button {
    width: 100%;
    justify-content: center;
  }
}
</style>
