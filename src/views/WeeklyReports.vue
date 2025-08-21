<template>
  <div>
    <div class="top-container">
      <div class="header-content">
        <div class="title-section">
          <i class="fas fa-calendar-week"></i>
          <h1>Weekly Report</h1>
        </div>
      </div>
    </div>

    <div class="patients-list-container">
      <div class="title-container">
        <div class="search-section">
          <div class="search-container">
            <i class="fas fa-search search-icon"></i>
            <input 
              type="text" 
              v-model="searchQuery" 
              placeholder="Search by Name, Address, or Contact" 
              class="search-bar"
            />
          </div>
        </div>
        <div class="action-section">
          <div class="date-filter">
            <input 
              type="date" 
              v-model="selectedDate"
              :max="minDate"
              class="date-input"
              @change="updateWeekRange"
            />
          </div>
          <button @click="exportToExcel" class="action-button">
            <i class="fas fa-file-export"></i>
            Export
          </button>
          <button @click="generatePDF" class="action-button">
            <i class="fas fa-file-pdf"></i>
            Generate Report
          </button>
        </div>
      </div>

      <div class="table-container">
        <div class="table-wrapper">
          <table v-if="paginatedPatients.length > 0">
            <thead>
              <tr>
                <th>NO.</th>
                <th>NAME</th>
                <th>AGE</th>
                <th>GENDER</th>
                <th>CONTACT</th>
                <th>CATEGORY</th>
                <th>VACCINE RECORD</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(patient, index) in paginatedPatients" :key="index">
                <td>{{ index + 1 }}</td>
                <td>{{ fullName(patient) }}</td>
                <td>{{ calculateAge(patient.birthdate) }}</td>
                <td>{{ patient.sex === 'male' ? 'M' : 'F' }}</td>
                <td>0{{ patient.contact }}</td>
                <td>
                  <span :class="['badge', getCategoryName(patient.expcateg).class]">
                    {{ getCategoryName(patient.expcateg).name }}
                  </span>
                </td>
                <td><button class="edit-button" @click="viewRecord(patient)">VIEW</button></td>
              </tr>
            </tbody>
          </table>
          <div v-else class="no-results">
            <div class="no-results-content">
              <i class="fas fa-search"></i>
              <h3>No Patients Found</h3>
              <p>{{ searchQuery ? 'Try adjusting your search terms' : 'No patients have been added yet' }}</p>
            </div>
          </div>
        </div>

        <!-- Pagination -->
        <div class="pagination-container" v-if="totalPages > 1">
          <button 
            class="pagination-button" 
            :disabled="currentPage === 1"
            @click="prevPage"
          >
            Previous
          </button>
          <span class="page-info">Page {{ currentPage }} of {{ totalPages }}</span>
          <button 
            class="pagination-button" 
            :disabled="currentPage === totalPages"
            @click="nextPage"
          >
            Next
          </button>
        </div>
      </div>
    </div>

    <!-- View Modal -->
    <div class="modal" v-if="showEditModal">
      <div class="modal-content">
        <div class="modal-header">
          <h2>{{editedPatient.fname}} {{ editedPatient.lname }}'s Vaccine Record</h2>
        </div>
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">Personal Info</h3>
          </div>
          <div class="card-content">
            <div><strong>Age:</strong> {{ calculateAge(editedPatient.birthdate) }}</div>
            <div><strong>Address:</strong> {{ editedPatient.address }}</div>
            <div><strong>Sex at Birth:</strong> {{ editedPatient.sex === 'male' ? 'M' : 'F' }}</div>
            <div><strong>Contact:</strong> 0{{ editedPatient.contact }}</div>
          </div>
        </div>
        
        <!-- Exposure Info Card -->
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">Exposure Details</h3>
          </div>
          <div class="card-content">
            <div><strong>Date of Exposure:</strong> {{ formatDate(editedPatient.expdate) }}</div>
            <div><strong>Address of Exposure:</strong> {{ editedPatient.expplace }}</div>
            <div><strong>Type of Exposure:</strong> {{ editedPatient.exptype }}</div>
            <div><strong>Source of Exposure:</strong> {{ editedPatient.expsource }}</div>
            <div><strong>Site of Exposure:</strong> {{ editedPatient.expsite }}</div>
            <div><strong>Washing of Bite Wound:</strong> {{ editedPatient.wash === 0 ? 'NO' : 'YES' }}</div>
            <div><strong>Category of Exposure:</strong> {{ editedPatient.expcateg }}</div>
          </div>
        </div>
        <div class="card">
          <div class="card-header">
            <h3 class="card-title">Vaccination Schedules</h3>
          </div>
          <div class="card-content">
            <div v-if="editedPatient.booster === 1">
              <div style="margin-top: 10px;"><strong>Booster Schedule: </strong>{{ formatDate(editedPatient.boost_date) }}<i class="fas fa-check green-check"></i></div>
            </div>
            <div v-else>
              <div style="margin-top: 1px; margin-bottom: 2px"><strong>Schedules:</strong></div>
              <div><strong>Day 0:</strong> {{ formatDate(editedPatient.date0) }}<i class="fas fa-check green-check"></i></div>
              <div><strong>Day 3:</strong> {{ formatDate(editedPatient.date3) }}<template v-if="editedPatient.day3 === 1"><i class="fas fa-check green-check"></i></template></div>
              <div><strong>Day 7:</strong> {{ formatDate(editedPatient.date7) }}<template v-if="editedPatient.day7 === 1"><i class="fas fa-check green-check"></i></template></div>
              <div><strong>Day 28:</strong> {{ formatDate(editedPatient.date28) }}<template v-if="editedPatient.day28 === 1"><i class="fas fa-check green-check"></i></template></div>
            </div>
          </div>
        </div>

        <div class="button-group">
          <button class="cancel-button" @click="showEditModal = false">CLOSE</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import Swal from 'sweetalert2';
import axios from 'axios';
import * as XLSX from 'xlsx';
import { saveAs } from 'file-saver';
import jsPDF from 'jspdf';
import 'jspdf-autotable';

export default {
  name: 'NewPatients',
  data() {
    return {
      patients: [],
      showAddModal: false,
      showEditModal: false,
      currentPage: 1,
      rowsPerPage: 10,
      searchQuery: '',
      newPatient: { 
        user_id: '',
        expdate: '',
        exptype: '',
        expplace: '',
        expsource: '',
        expsite: '',
        wash: '',
      },
      editedPatient: {
        vacc_id: '',
        user_id: '',
        expcateg: '',
        day0: '',
        expdate: '',
        expplace: '',
        expsource: '',
        expsite: '',
        wash: ''
      },
      selectedDate: new Date().toISOString().substr(0, 10),
      startOfWeek: '',
      endOfWeek: '',
      logoHealthImg: null,
      gapoLogoImg: null,
    };
  },
  mounted() {
    this.fetchPatients();
    this.updateWeekRange();
    this.preloadImages();
  },
  computed: {
    minDate() {
      return new Date().toISOString().split("T")[0];
    },
    filteredPatients() {
      return this.patients.filter(patient => {
        return (
          (patient.status == 5 || patient.status == 3 || patient.status == 1 || patient.status == 2 || patient.status == 4) &&
          this.matchesSearchQuery(patient) &&
          // (patient.date0 >= this.startOfWeek && patient.date0 <= this.endOfWeek) &&
          (patient.is_updated >= this.startOfWeek && patient.is_updated <= this.endOfWeek)
        );
      })
      .sort((a, b) => {
        if (a.expcateg == 3 && b.expcateg != 3) {
          return -1; 
        }
        if (a.expcateg != 3 && b.expcateg == 3) {
          return 1; 
        }
        const dateA = new Date(a.expdate);
        const dateB = new Date(b.expdate);
        return dateA - dateB; 
      });
    },
    paginatedPatients() {
      const start = (this.currentPage - 1) * this.rowsPerPage;
      const end = start + this.rowsPerPage;
      return this.filteredPatients.slice(start, end);
    },
    totalPages() {
      return Math.max(1, Math.ceil(this.filteredPatients.length / this.rowsPerPage));
    },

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
  generatePDF() {
  const doc = new jsPDF();
  const pageWidth = doc.internal.pageSize.getWidth();

  if (this.logoHealthImg) {
    doc.addImage(this.logoHealthImg, 'PNG', 10, 10, 30, 30);
  }
  if (this.gapoLogoImg) {
    doc.addImage(this.gapoLogoImg, 'PNG', pageWidth - 40, 10, 30, 30);
  }

  // const selectedDateFormatted = new Date(this.selectedDate).toLocaleDateString('en-US', {
  //   year: 'numeric',
  //   month: 'long',
  //   day: 'numeric'
  // });

  const titleLines = [
    'Department of Health - Center for Health Development',
    'ABTC Olongapo City Weekly Report',
    'May 25, 2025 - May 29, 2025'
  ];

  doc.setFontSize(10);
  titleLines.forEach((line, i) => {
    const textWidth = doc.getTextWidth(line);
    const pageWidth = doc.internal.pageSize.getWidth();
    doc.text(line, (pageWidth - textWidth) / 2, 20 + i * 6);
  });

  let yOffset = 15 + titleLines.length * 6 + 20;

  const allBarangays = [
    'Asinan', 'Banicain', 'Barretto', 'New Cabalan', 'Old Cabalan', 'East Bajac-Bajac',
    'East Tapinac', 'Gordon Heights', 'New Ilalim', 'New Kababae', 'Kalaklan',
    'New Kalalake', 'Mabayuan', 'Pag-Asa', 'Sta. Rita', 'West Bajac-Bajac',
    'West Tapinac', 'Others'
  ];
  const allCategories = { 1: 'Cat I', 2: 'Cat II', 3: 'Cat III' };

  const ageGroups = { '0-17': 0, '18-30': 0, '31-45': 0, '46-60': 0, '61+': 0 };
  const sexDistribution = { M: 0, F: 0 };
  const addressMap = Object.fromEntries(allBarangays.map(b => [b, 0]));
  const exposureCategories = Object.fromEntries(Object.values(allCategories).map(c => [c, 0]));
  const animalDistribution = { Cat: 0, Dog: 0, Others: 0 };
  let completedVaccines = 0;
  let boosterShots = 0;
  let firstDosage = 0;
  let secondDosage = 0;

  this.filteredPatients.forEach(patient => {
    const age = this.calculateAge(patient.birthdate);
    if (age <= 17) ageGroups['0-17']++;
    else if (age <= 30) ageGroups['18-30']++;
    else if (age <= 45) ageGroups['31-45']++;
    else if (age <= 60) ageGroups['46-60']++;
    else ageGroups['61+']++;

    const sex = patient.sex === 'male' ? 'M' : 'F';
    sexDistribution[sex]++;

    const barangay = allBarangays.includes(patient.expplace) ? patient.expplace : 'Others';
    addressMap[barangay]++;

    const source = ['Cat', 'Dog'].includes(patient.expsource) ? patient.expsource : 'Others';
    animalDistribution[source]++;

    const categoryLabel = allCategories[patient.expcateg] || 'Unknown';
    if (Object.prototype.hasOwnProperty.call(exposureCategories, categoryLabel)) {
      exposureCategories[categoryLabel]++;
    }

    if (patient.day7 === 1) completedVaccines++;
    if (patient.booster === 1) boosterShots++;
    if (patient.day3 === 0 && patient.booster === 0) firstDosage++;
    if (patient.day3 === 1 && patient.day7 === 0) secondDosage++;
  });

  function formatTableData(entries) {
    const data = entries.map(([label, count], idx) => [idx + 1, label, count]);
    const total = entries.reduce((sum, [, count]) => sum + count, 0);
    data.push(['', 'TOTAL', total]);
    return data;
  }

  // Updated addTableTitle - left aligned at 15 units from left edge
  function addTableTitle(doc, text, yOffset) {
    doc.setFontSize(11);
    const leftMargin = 15;
    doc.text(text, leftMargin, yOffset);
    return yOffset + 6;
  }

  const addressData = formatTableData(Object.entries(addressMap).sort((a, b) => b[1] - a[1]));
  yOffset = addTableTitle(doc, 'Patient Distribution by Barangay', yOffset);
  doc.autoTable({
    head: [['No.', 'Barangay', 'Total Patients']],
    body: addressData,
    startY: yOffset,
    theme: 'grid',
    styles: { halign: 'center' },
    headStyles: { fillColor: [22, 160, 133] }
  });
  yOffset = doc.lastAutoTable.finalY + 10;

  const ageData = formatTableData(Object.entries(ageGroups));
  yOffset = addTableTitle(doc, 'Patient Distribution by Age Group', yOffset);
  doc.autoTable({
    head: [['No.', 'Age Group', 'Number of Patients']],
    body: ageData,
    startY: yOffset,
    theme: 'grid',
    styles: { halign: 'center' },
    headStyles: { fillColor: [41, 128, 185] }
  });
  doc.addPage();
  yOffset = 20;

  const sexData = formatTableData(Object.entries(sexDistribution));
  yOffset = addTableTitle(doc, 'Patient Distribution by Sex at Birth', yOffset);
  doc.autoTable({
    head: [['No.', 'Sex at Birth', 'Number of Patients']],
    body: sexData,
    startY: yOffset,
    theme: 'grid',
    styles: { halign: 'center' },
    headStyles: { fillColor: [231, 76, 60] }
  });
  yOffset = doc.lastAutoTable.finalY + 10;

  const categoryData = formatTableData(Object.entries(exposureCategories));
  yOffset = addTableTitle(doc, 'Patient Distribution by Exposure Category', yOffset);
  doc.autoTable({
    head: [['No.', 'Exposure Category', 'Number of Patients']],
    body: categoryData,
    startY: yOffset,
    theme: 'grid',
    styles: { halign: 'center' },
    headStyles: { fillColor: [52, 152, 219] }
  });
  yOffset = doc.lastAutoTable.finalY + 10;

  const animalData = formatTableData(Object.entries(animalDistribution));
  yOffset = addTableTitle(doc, 'Patient Distribution by Biting Animal', yOffset);
  doc.autoTable({
    head: [['No.', 'Biting Animal', 'Number of Patients']],
    body: animalData,
    startY: yOffset,
    theme: 'grid',
    styles: { halign: 'center' },
    headStyles: { fillColor: [243, 156, 18] }  // Orange shade
  });
  yOffset = doc.lastAutoTable.finalY + 10;

  const vaccineEntries = [
    ['First Dosage', firstDosage],
    ['Second Dosage', secondDosage],
    ['Completed Vaccination', completedVaccines],
    ['Received Booster Shot', boosterShots]
  ];
  const vaccineData = formatTableData(vaccineEntries);
  yOffset = addTableTitle(doc, 'Vaccination Summary', yOffset);
  doc.autoTable({
    head: [['No.', 'Vaccination Status', 'Number of Patients']],
    body: vaccineData,
    startY: yOffset,
    theme: 'grid',
    styles: { halign: 'center' },
    headStyles: { fillColor: [142, 68, 173] }
  });

  doc.save(`ABTC_Weekly_Report.pdf`);
}
,
    updateWeekRange() {
      const selected = new Date(this.selectedDate);
      const start = new Date(selected);
      start.setDate(selected.getDate() - selected.getDay());
      const end = new Date(start);
      end.setDate(start.getDate() + 6);
      this.startOfWeek = start.toISOString().substr(0, 10);
      this.endOfWeek = end.toISOString().substr(0, 10);
    },
    viewRecord(patient) {
      this.showEditModal = true;
      this.editedPatient = { ...patient };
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
    getStatusText(status) {
      if (status === 1) return "With One";
      if (status === 3 || status === 5) return "Follow-up";
      return ""; // Default case
    },
    getCategoryName(expcateg) {
      if (expcateg == 1) {
        return { name: 'Cat I', class: 'badge-success' };
      }
      if (expcateg == 2) {
        return { name: 'Cat II', class: 'badge-warning' };
      }
      if (expcateg == 3) {
        return { name: 'Cat III', class: 'badge-danger' };
      }
      return { name: 'Unknown', class: 'badge-secondary' };
    },
    exportToExcel() {
      const sortedPatients = [...this.filteredPatients].sort((a, b) => a.lname.localeCompare(b.lname));

      const patientData = sortedPatients.map(patient => {
      const isBooster = patient.booster === 1;
      const age = this.calculateAge(patient.birthdate);

    let ageCategory = '';
    if (age < 15) {
      ageCategory = 'Less than 15 years old';
    } else if (age > 15) {
      ageCategory = 'More than 15 years old';
    } else if (age == 15) {
      ageCategory = '15 years old';
    }

    return {
      "Last Name": patient.lname,
      "Name": patient.fname,
      "Middle Name": patient.mname,
      "Barangay": patient.address,
      "Sex at Birth": patient.sex,
      "Date of Birth": patient.birthdate,
      "Age": this.calculateAge(patient.birthdate),
      "> 15 y/o or < 15 y/o": ageCategory,
      "Contact": `0${patient.contact}`,
      "Date of Exposure": this.formatDate(patient.expdate),
      "Type of Exposure": patient.exptype,
      "Site of Exposure": patient.expsite,
      "Kind of Biting Animal": patient.expsource,
      "D0": isBooster ? '' : this.formatDate(patient.date0),
      "D3": isBooster ? '' : this.formatDate(patient.date3),
      "D7": isBooster ? '' : this.formatDate(patient.date7),
      "D28": isBooster ? '' : this.formatDate(patient.date28),
      "Washing of Bite Wound": patient.wash === 0 ? 'NO' : 'YES',
      "Status of Animal": "Alive",
      "Booster": patient.booster == 0 ? 'NO' : 'YES',
    };
  });

  if (patientData.length === 0) {
    Swal.fire('No data to export', 'The filtered list is empty!', 'info');
    return;
  }

  // Create a new worksheet from the data, but without default headers
  const worksheet = XLSX.utils.json_to_sheet(patientData, {
    header: []  // This prevents the default header from being added
  });

  // Define header style
  const headerStyle = {
    fill: { fgColor: { rgb: '93C47D' } }, // Light green background color
    font: { bold: true, color: { rgb: 'FFFFFF' } }, // White font color and bold text
    alignment: { horizontal: 'center', vertical: 'center' },
  };

  // Set headers in the first row (A1, B1, C1, ...)
  const headerKeys = Object.keys(patientData[0]);
  headerKeys.forEach((key, index) => {
    const cellAddress = { r: 0, c: index }; // Row 1 (index 0), Column index
    const cellRef = XLSX.utils.encode_cell(cellAddress);
    worksheet[cellRef] = {
      v: key,
      s: headerStyle,  // Apply the style
    };
  });

  // Start adding the patient data from row 2 (A2, B2, ...)
  XLSX.utils.sheet_add_json(worksheet, patientData, {
    origin: 'A2',  // Data starts at row 2
    skipHeader: true, // Skip header as we've already manually set it
  });

  // Adjust column width automatically
  worksheet['!cols'] = Object.keys(patientData[0]).map(() => ({ wch: 20 }));

  // Create a new workbook and append the worksheet
  const workbook = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(workbook, worksheet, "DATABASE");

  // Write the file and trigger the download
  const excelBuffer = XLSX.write(workbook, { bookType: 'xlsx', type: 'array' });
  const data = new Blob([excelBuffer], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });

  saveAs(data, "NARIS OPCEN - Weekly Report.xlsx");
},
    matchesSearchQuery(patient) {
      const query = this.searchQuery.toLowerCase();
      return (
        this.fullName(patient).toLowerCase().includes(query) ||
        patient.address.toLowerCase().includes(query) ||
        patient.contact.toString().includes(query)
      );
    },
    getPatientImage(userPhoto) {
      try {
        return require(`../assets/${userPhoto}`);
      } catch (e) {
        return require('../assets/profile.jpg');
      }
    },
    updateStatus(patient) {
      Swal.fire({
        title: 'Are you sure?',
        text: "Do you want to queue the patient?",
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes, proceed queuing!'
      }).then((result) => {
        if (result.isConfirmed) {
          // Proceed with the update if the user confirms
          axios.put(`http://127.0.0.1:8000/api/queue/${patient.vacc_id}`)
            .then(() => {
              Swal.fire({
                title: 'Success',
                text: 'Patient queued successfully!',
                icon: 'success',
                confirmButtonText: 'OK'
              });
              this.fetchPatients(); // Fetch updated patient list
            })
            .catch(error => {
              Swal.fire({
                title: 'Error',
                text: 'Failed to queue patient.',
                icon: 'error',
                confirmButtonText: 'OK'
              });
              console.error('Error updating status:', error);
            });
        }
      });
    },
    formatDate(dateString) {
      const date = new Date(dateString);
      const options = { month: 'long', day: 'numeric', year: 'numeric' };
      return date.toLocaleDateString('en-US', options);
    },
    getCurrentDate() {
      const now = new Date();
      const monthNames = ["January", "February", "March", "April", "May", "June",
      "July", "August", "September", "October", "November", "December"];
      const month = monthNames[now.getMonth()];
      const day = now.getDate();
      const year = now.getFullYear();
      return `${month} ${day}, ${year}`;
    },
    getFutureDate(days) {
      const now = new Date();
      const futureDate = new Date(now.setDate(now.getDate() + days));
      const monthNames = ["January", "February", "March", "April", "May", "June",
      "July", "August", "September", "October", "November", "December"];
      const month = monthNames[futureDate.getMonth()];
      const day = futureDate.getDate();
      const year = futureDate.getFullYear();
      return `${month} ${day}, ${year}`;
    },
    calculateAge(birthdate) {
      const today = new Date();
      const birthDate = new Date(birthdate);
      let age = today.getFullYear() - birthDate.getFullYear();
      const monthDiff = today.getMonth() - birthDate.getMonth();
      if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
        age--;
      }
      return age;
    },
    submitForm() {
      Swal.fire({
        title: 'Are you sure?',
        text: "Do you want to submit this record?",
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes, submit it!'
      }).then((result) => {
        if (result.isConfirmed) {
          // Proceed with the form submission if the user confirms
          axios.post('http://127.0.0.1:8000/api/record', this.newPatient)
            .then(() => {
              Swal.fire({
                title: 'Success',
                text: 'Record added successfully!',
                icon: 'success',
                confirmButtonText: 'OK'
              });
              this.showAddModal = false; // Close modal after successful submission
              this.fetchPatients(); // Fetch updated patient list

              // Reset form fields if needed
              this.newPatient = {
                user_id: '',
                expdate: '',
                exptype: '',
                expsource: '',
                expplace: '',
                expsite: '',
                wash: '',
              };
            })
            .catch(error => {
              Swal.fire({
                title: 'Error',
                text: 'Failed to add record.',
                icon: 'error',
                confirmButtonText: 'OK'
              });
              console.error('Error adding record:', error);
            });
        }
      });
    },
    fetchPatients() {
      axios.get('http://127.0.0.1:8000/api/record')
        .then((response) => {
          const recordData = response.data;

          const userIds = recordData.map(patient => patient.user_id);
          axios.get('http://127.0.0.1:8000/api/user', { params: { ids: userIds }})
            .then((userResponse) => {
              const userData = userResponse.data;

              const patients = recordData.map(record => {
                const user = userData.find(user => user.user_id === record.user_id);
                return {
                  ...record,
                  fname: user.fname,
                  mname: user.mname,
                  lname: user.lname,
                  extension: user.extension,
                  birthdate: user.birthdate,
                  address: user.address,
                  contact: user.contact,
                  sex: user.sex,
                  user_photo: user.user_photo,
                };
              });

              this.patients = patients;
            })
            .catch(error => {
              console.error('Error fetching user data:', error);
            });
        })
        .catch(error => {
          console.error('Error fetching record data:', error);
        });
    },
    editPatient(patient) {
      this.editedPatient = { ...patient };
      this.showEditModal = true;
    },
    fullName(patient) {
      let nameParts = [];
      if (patient.fname) nameParts.push(patient.fname);
      if (patient.mname) nameParts.push(patient.mname.charAt(0) + '.');
      if (patient.lname) nameParts.push(patient.lname);
      if (patient.extension) nameParts.push(patient.extension);
      return nameParts.join(' ');
    },
    submitEdit() {
      axios.put(`http://127.0.0.1:8000/api/record/${this.editedPatient.vacc_id}`, {expcateg: this.editedPatient.expcateg})
        .then(response => {
          console.log('Record updated successfully:', response.data);
          this.showEditModal = false;
          this.fetchPatients();
        })
        .catch(error => {
          console.error('Error updating record:', error);
        });
    },
    resetFormFields() {
      this.newPatient = {
        fname: '',
        mname: '',
        lname: '',
        extension: '',
        address: '',
        sex: '',
        birthdate: '',
        contact: '',
        email: '',
        password: ''
      };
    }
  }
}
</script>


<style scoped>
.top-container {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
  padding: 1rem;
  border-radius: 12px;
  margin: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: white;
}

.title-section {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.title-section i {
  font-size: 2.5rem;
}

.title-section h1 {
  margin: 0;
  font-size: 2rem;
  font-weight: 600;
  letter-spacing: 0.5px;
}

.patients-list-container {
  padding: 0;
  margin: 0 2rem;
}

.title-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  margin-top:-2rem;
}

.search-section {
  flex: 1;
  max-width: 600px;
}

.search-container {
  position: relative;
  width: 100%;
  display: flex;
  align-items: center;
}

.search-bar {
  padding: 0 1rem 0 3.2rem !important;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  background-color: #f8f9fa;
  line-height: 42px;
  height: 42px;
  width: 100%;
  transition: all 0.3s ease;
}

.search-bar:focus {
  outline: none;
  border-color: #169d53;
  background-color: white;
  box-shadow: 0 0 0 3px rgba(22, 157, 83, 0.1);
}

.search-icon {
  position: absolute;
  left: 0.8rem !important;
  top: 50%;
  transform: translateY(-50%);
  color: #666;
  font-size: 0.9rem;
  pointer-events: none;
}

.action-section {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.date-input {
  padding: 0 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  background-color: #f8f9fa;
  line-height: 42px;
  height: 42px;
  transition: all 0.3s ease;
}

.date-input:focus {
  outline: none;
  border-color: #169d53;
  background-color: white;
  box-shadow: 0 0 0 3px rgba(22, 157, 83, 0.1);
}

.action-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  background-color: #169d53;
  color: white;
  border: none;
  height: 42px;
  padding: 0 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.2);
}

.action-button:hover {
  background-color: #0f6c44;
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(22, 157, 83, 0.3);
}

.table-container {
  border: 1px solid #169d53;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  background: white;
  display: flex;
  flex-direction: column;
  height: 550px;
}

.table-wrapper {
  flex: 1;
  overflow: auto;
  position: relative;
}

table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-family: 'Quicksand', sans-serif;
}

thead {
  position: sticky;
  top: 0;
  z-index: 1;
  background-color: #169d53;
}

th {
  background-color: #169d53;
  color: white;
  font-weight: 600;
  text-transform: uppercase;
  font-size: 0.9rem;
  letter-spacing: 0.5px;
  padding: 15px 8px;
  text-align: center;
  border-bottom: 1px solid #e0e0e0;
  white-space: nowrap;
}

tbody tr {
  transition: all 0.2s ease;
  border-bottom: 1px solid #e0e0e0;
}

tbody tr:hover {
  background-color: #f8f9fa;
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

td {
  padding: 12px 8px;
  text-align: center;
  font-size: 0.95rem;
  color: #333;
  vertical-align: middle;
}

.badge {
  padding: 6px 12px;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.85rem;
  display: inline-block;
  min-width: 100px;
}

.badge-success {
  background-color: #28a745;
  color: white;
}

.badge-warning {
  background-color: #ffae42;
  color: black;
}

.badge-danger {
  background-color: #dc3545;
  color: white;
}

.badge-secondary {
  background-color: #6c757d;
  color: white;
}

.edit-button {
  background-color: #169d53;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  font-weight: 500;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.2s ease;
  margin: 0 4px;
  min-width: 80px;
}

.edit-button:hover {
  background-color: #0f6c44;
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.2);
}

.no-results {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f8f9fa;
  border-radius: 8px;
}

.no-results-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  color: #666;
  padding: 2rem;
}

.no-results-content i {
  font-size: 3rem;
  color: #169d53;
  opacity: 0.5;
}

.no-results-content h3 {
  margin: 0;
  font-size: 1.4rem;
  font-weight: 600;
  color: #333;
}

.no-results-content p {
  margin: 0;
  font-size: 1rem;
  color: #666;
  text-align: center;
}

.pagination-container {
  padding: 20px;
  background-color: #f8f9fa;
  border-top: 1px solid #e0e0e0;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
}

.pagination-button {
  padding: 10px 24px;
  border: 1px solid #169d53;
  background-color: white;
  color: #169d53;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
  font-size: 1rem;
  transition: all 0.2s ease;
}

.pagination-button:hover:not(:disabled) {
  background-color: #169d53;
  color: white;
}

.pagination-button:disabled {
  background-color: #f1f1f1;
  border-color: #ccc;
  color: #999;
  cursor: not-allowed;
}

.page-info {
  font-size: 1rem;
  color: #666;
  font-weight: 500;
}

/* Modal styles */
.modal {
  display: flex;
  align-items: center;
  justify-content: center;
  position: fixed;
  z-index: 1;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
}

.modal-content {
  background-color: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
  max-width: 600px;
  width: 90%;
  position: relative;
  text-align: left;
}

.modal-header {
  background-color: #339933;
  color: white;
  padding: 1px;
  border-top-left-radius: 8px;
  border-top-right-radius: 8px;
  font-size: 1.2rem;
  letter-spacing: 1.5px;
  font-weight: bold;
  text-align: center;
  margin: -20px;
}

.card {
  background: #f9f9f9;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.1);
  border: 1px solid #ccc;
  margin-bottom: -20px;
  margin-top: 35px;
  width: 100%;
  box-sizing: border-box;
}

.card-header {
  background-color: #1f9d60;
  color: white;
  border-top-left-radius: 8px;
  border-top-right-radius: 8px;
  text-align: center;
  margin-top: -15px;
  margin-left: -15px;
  margin-right: -15px;
}

.card-title {
  font-size: 16px;
  margin-bottom: 6px;
  margin-top: -5px;
  font-weight: 1000;
  letter-spacing: 1px;
}

.card-content {
  font-weight: 300;
  font-size: 14px;
  line-height: 1.4;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 5px;
}

.button-group {
  display: flex;
  justify-content: flex-end;
  margin-top: 40px;
  gap: 1rem;
}

.cancel-button {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  background-color: #dc3545;
  color: white;
  font-weight: 600;
  transition: all 0.3s ease;
}

.cancel-button:hover {
  background-color: #d42738;
}

.green-check {
  color: #169d53;
  margin-left: 0.5rem;
}
</style>