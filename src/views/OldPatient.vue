<template>
  <div class="top-container">
    <div class="header-content">
      <div class="title-section">
      <i class="fas fa-user"></i>
        <h1>No Dosage / Booster</h1>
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
        <button @click="exportToExcel" class="action-button">
          <i class="fas fa-file-export"></i>
          Export to Excel
        </button>
        <button class="action-button" @click="showAddModal = true">
          <i class="fas fa-plus"></i>
          Create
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
        <th>ADDRESS</th>
        <th>DOSAGE STATUS</th>
        <th>ACTION</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(patient, index) in paginatedPatients" :key="index">
        <td>{{ index + 1 }}</td>
        <td>{{ fullName(patient) }}</td>
        <td>{{ patient.address }}</td>
              <td>
                <span :class="['badge', getStatusText(patient.booster).class]">
          {{ getStatusText(patient.booster).name }}
                </span>
        </td>
              <td>
                <button 
          class="edit-button" 
          @click="patient.booster === 1 ? provideBoosterRecord(patient) : editPatient(patient)"
        >
          {{ patient.booster === 1 ? 'Provide Booster' : 'Provide Vaccination' }}
                </button>
              </td>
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

  <!--EDIT MODAL-->
  <div class="modal" v-if="showEditModal">
    <div class="modal-content">
      <div class="modal-header">
      <h2>{{editedPatient.fname}} {{editedPatient.lname}}'s Vaccine Record</h2>
      </div>
      <div class="modal-body">
      <div class="text-info">
            <div><strong>AGE:</strong> {{ calculateAge(editedPatient.birthdate) }}</div>
            <div><strong>ADDRESS:</strong> {{ editedPatient.address }}</div>
            <div><strong>SEX AT BIRTH:</strong> {{ editedPatient.sex === 'male' ? 'M' : 'F' }}</div>
            <div><strong>CONTACT:</strong> 0{{ editedPatient.contact }}</div>
            <div class="id-info">
              <div><strong>Date of Exposure:</strong> {{ formatDate(editedPatient.expdate) }}</div>
              <div><strong>Address of Exposure:</strong> {{ editedPatient.expplace }}</div>
              <div><strong>Type of Exposure:</strong> {{ editedPatient.exptype }}</div>
              <div><strong>Source of Exposure:</strong> {{ editedPatient.expsource }}</div>
              <div><strong>Site of Exposure:</strong> {{ editedPatient.expsite }}</div>
              <div style="margin-bottom: 15px;"><strong>Washing of Bite Wound:</strong> {{ editedPatient.wash === 0 ? 'NO' : 'YES' }}</div>
            </div>
        </div>
        <div class="form-grid">
          <div class="form-group">
            <label for="edited-expcateg"><strong>Category of Exposure:</strong></label>
            <select id="edited-expcateg" v-model="editedPatient.expcateg" required>
              <option value="1">Category I Exposure (no risk)</option>
              <option value="2">Category II Exposure (minor)</option>
              <option value="3">Category III Exposure (severe)</option>
            </select>
          </div>

          <div v-if="editedPatient.booster === 1">
          <div style="margin-top: 15px;"><strong>Booster Date:</strong> {{ this.getCurrentDate() }}</div>
          </div>
          <div v-else>
          <div style="margin-top: 15px;"><strong>Day 0:</strong> {{ this.getCurrentDate() }}</div>
          <div><strong>Day 3:</strong> {{ this.getFutureDate(3) }}</div>
          <div><strong>Day 7:</strong> {{ this.getFutureDate(7) }}</div>
          <div><strong>Day 28:</strong> {{ this.getFutureDate(28) }}</div>
        </div>
        </div>
      </div>
      <div class="modal-footer">
        <button class="cancel-button" @click="showEditModal = false">Cancel</button>
        <button type="submit" @click="submitEdit" class="submit-button">Provide Record</button>
      </div>
    </div>
  </div>

  <!--ADD MODAL-->
  <div class="modal" v-if="showAddModal">
  <div class="modal-content">
      <div class="modal-header">
    <h2>Add New Record</h2>
      </div>
      <div class="modal-body">
        <div class="form-grid">
        <div class="form-group">
            <label for="user_id">Patient <span class="required">*</span></label>
          <select id="user_id" v-model="newPatient.user_id" required>
              <option value="" disabled selected>Select a patient</option>
            <option v-for="user in availableUsers" :key="user.user_id" :value="user.user_id">{{ userFullName(user) }}</option>
          </select>
        </div>

        <div class="form-group">
            <label for="expdate">Date of Exposure <span class="required">*</span></label>
            <input 
              type="date" 
              id="expdate" 
              v-model="newPatient.expdate" 
              :max="getCurrentDate()" 
              required
              placeholder="Select exposure date"
            >
        </div>

        <div class="form-group">
            <label for="expplace">Address of Exposure <span class="required">*</span></label>
            <select id="expplace" v-model="newPatient.expplace" required>
              <option value="" disabled selected>Select exposure location</option>
            <option value="Asinan">Asinan</option>
            <option value="Banicain">Banicain</option>
            <option value="Barretto">Barretto</option>
            <option value="New Cabalan">New Cabalan</option>
            <option value="Old Cabalan">Old Cabalan</option>
            <option value="East Bajac-Bajac">East Bajac-Bajac</option>
            <option value="East Tapinac">East Tapinac</option>
            <option value="Gordon Heights">Gordon Heights</option>
            <option value="New Ilalim">New Ilalim</option>
            <option value="New Kababae">New Kababae</option>
            <option value="Kalaklan">Kalaklan</option>
            <option value="New Kalalake">New Kalalake</option>
            <option value="Mabayuan">Mabayuan</option>
            <option value="Pag-Asa">Pag-Asa</option>
            <option value="Sta. Rita">Sta. Rita</option>
            <option value="West Bajac-Bajac">West Bajac-Bajac</option>
            <option value="West Tapinac">West Tapinac</option>
            <option value="Others">Others</option>
          </select>
        </div>

        <div class="form-group">
            <label for="expsource">Source of Exposure <span class="required">*</span></label>
            <select id="expsource" v-model="newPatient.expsource" required>
              <option value="" disabled selected>Select exposure source</option>
            <option value="Dog">Dog</option>
            <option value="Cat">Cat</option>
            <option value="Others">Others</option>
          </select>
      </div>

        <div class="form-group">
            <label for="exptype">Type of Exposure <span class="required">*</span></label>
            <select id="exptype" v-model="newPatient.exptype" required>
              <option value="" disabled selected>Select exposure type</option>
            <option value="Bite">Bite</option>
            <option value="Non-Bite">Non-Bite</option>
          </select>
        </div>

        <div class="form-group">
            <label for="expsite">Site of Exposure <span class="required">*</span></label>
            <select id="expsite" v-model="newPatient.expsite" required>
              <option value="" disabled selected>Select exposure site</option>
            <option value="L. Hand">Left Hand</option>
            <option value="R. Hand">Right Hand</option>
            <option value="L. Arm">Left Arm</option>
            <option value="R. Arm">Right Arm</option>
            <option value="L. Leg">Left Leg</option>
            <option value="R. Leg">Right Leg</option>
            <option value="L. Foot">Left Foot</option>
            <option value="R. Foot">Right Foot</option>
            <option value="Head Part">Head Part</option>
          </select>
        </div>

        <div class="form-group">
            <label for="wash">Was Wound Washed? <span class="required">*</span></label>
            <select id="wash" v-model="newPatient.wash" required>
              <option value="" disabled selected>Select wound wash status</option>
            <option value="1">Yes</option>
            <option value="0">No</option>
          </select>
        </div>
      </div>
    </div>
      <div class="modal-footer">
        <button class="modal-button cancel" @click="showAddModal = false">
          <i class="fas fa-times"></i>
          Cancel
        </button>
        <button class="modal-button submit" @click="submitForm">
          <i class="fas fa-check"></i>
          Submit
        </button>
    </div>
  </div>
</div>

  <!--VIEW MODAL-->
<div class="modal" v-if="showViewModal">
    <div class="modal-content">
      <div class="modal-header">
      <h2>{{viewPatient.fname}} {{ viewPatient.lname }}'s Vaccine Record</h2>
      </div>
      <div class="modal-body">
      <div class="text-info">
            <div><strong>AGE:</strong> {{ calculateAge(viewPatient.birthdate) }}</div>
            <div><strong>ADDRESS:</strong> {{ viewPatient.address }}</div>
            <div><strong>SEX AT BIRTH:</strong> {{ viewPatient.sex === 'male' ? 'M' : 'F' }}</div>
            <div><strong>CONTACT:</strong> 0{{ viewPatient.contact }}</div>
            <div class="id-info">
              <div><strong>Date of Exposure:</strong> {{ formatDate(viewPatient.expdate) }}</div>
              <div><strong>Address of Exposure:</strong> {{ viewPatient.expplace }}</div>
              <div><strong>Type of Exposure:</strong> {{ viewPatient.exptype }}</div>
              <div><strong>Source of Exposure:</strong> {{ viewPatient.expsource }}</div>
              <div><strong>Site of Exposure:</strong> {{ viewPatient.expsite }}</div>
              <div style="margin-bottom: 15px;"><strong>Washing of Bite Wound:</strong> {{ viewPatient.wash === 0 ? 'NO' : 'YES' }}</div>
              <div><strong>Category of Exposure:</strong> {{ viewPatient.expcateg }}</div>
            </div>
        </div>
        <div class="form-grid">
          <div class="form-group">
          <div style="margin-top: 17px;"><strong>Schedules:</strong></div>
              <div><strong>Day 0:</strong> {{ formatDate(viewPatient.date0) }}<i class="fas fa-check"></i></div>
              <div><strong>Day 3:</strong> {{ formatDate(viewPatient.date3) }}<template v-if="viewPatient.day3 === 1"><i class="fas fa-check"></i></template></div>
              <div><strong>Day 7:</strong> {{ formatDate(viewPatient.date7) }}<template v-if="viewPatient.day7 === 1"><i class="fas fa-check"></i></template></div>
              <div><strong>Day 28:</strong> {{ formatDate(viewPatient.date28) }}<template v-if="viewPatient.day28 === 1"><i class="fas fa-check"></i></template></div>
        </div>
      </div>
      </div>
      <div class="modal-footer">
        <button class="cancel-button" @click="showViewModal = false">Close</button>
      </div>
    </div>
  </div>
</template>

<script>
import Swal from 'sweetalert2';
import axios from 'axios';
import * as XLSX from 'xlsx';
import { saveAs } from 'file-saver';
export default {
  name: 'NewPatients',
  data() {
    return {
      availableUsers: [],
      patients: [],
      showAddModal: false,
      showEditModal: false,
      showViewModal: false,
      selectedDate: "",
      currentPage: 1,
      currentPage2: 1,
      rowsPerPage: 10,
      searchQuery: '',
      searchQuery2: '',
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
      viewPatient: {
        vacc_id: '',
        user_id: '',
        expcateg: '',
        day0: '',
        expdate: '',
        expplace: '',
        expsource: '',
        expsite: '',
        wash: ''
      }
    };
  },
  mounted() {
    this.fetchPatients();
    this.selectedDate = this.minDate;
    this.fetchAvailableUsers();
  },
  computed: {
    minDate() {
      const today = new Date();
      today.setDate(today.getDate() + 1); // Tomorrow
      return today.toISOString().split("T")[0]; // Format as YYYY-MM-DD
    },
    filteredPatients() {
      return this.patients.filter(patient => patient.status == 0 && this.matchesSearchQuery(patient));
    },
    filteredPatients2() {
      const options = { year: "numeric", month: "2-digit", day: "2-digit", timeZone: "Asia/Manila" };
      const philippineDate = new Date().toLocaleDateString("en-CA", options);

      console.log("Current Date (Philippines):", philippineDate);

      return this.patients.filter(patient => {
 
        return (
          (patient.status == 5 || patient.status == 3 || patient.status == 1) &&
          this.matchesSearchQuery2(patient) &&
          (
            (patient.day3 == 0 && patient.date3 == philippineDate) ||
            (patient.day7 == 0 && patient.date7 == philippineDate) ||
            (patient.day28 == 0 && patient.date28 == philippineDate)
          )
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
    paginatedPatients2() {
      const start = (this.currentPage2 - 1) * this.rowsPerPage;
      const end = start + this.rowsPerPage;
      return this.filteredPatients2.slice(start, end);
    },
    totalPages() {
      return Math.max(1, Math.ceil(this.filteredPatients.length / this.rowsPerPage));
    },
    totalPages2() {
      return Math.max(1, Math.ceil(this.filteredPatients2.length / this.rowsPerPage));
    },

  },
  methods: {
    provideBoosterRecord(patient) {
      Swal.fire({
        title: 'Provide Booster Record',
        text: `Are you sure you want to provide a booster record for ${patient.fname}?`,
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#ffae42',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes, provide record!'
      }).then((result) => {
        if (result.isConfirmed) {
          this.showEditModal = true;
          this.editedPatient = { ...patient };
        }
      });
    },
    viewRecord(patient) {
      this.showViewModal = true;
      this.viewPatient = { ...patient };
    },
    prevPage() {
      if (this.currentPage > 1) {
        this.currentPage--;
      }
    },
    nextPage() {
      if (this.currentPage < this.totalPages2) {
        this.currentPage++;
      }
    },
    prevPage2() {
      if (this.currentPage2 > 1) {
        this.currentPage2--;
      }
    },
    nextPage2() {
      if (this.currentPage2 < this.totalPages2) {
        this.currentPage2++;
      }
    },
    getStatusText(booster) {
      if (booster == 0) {
        return { name: 'No Dosage', class: 'green' };
      }
      if (booster == 1) {
        return { name: 'Booster', class: 'yellow-orange' };
      }
      return { name: 'Unknown', class: 'red' }; // Default case
    },
    getCategoryName(expcateg) {
      if (expcateg == 1) {
        return { name: 'Cat I', color: 'green' };
      }
      if (expcateg == 2) {
        return { name: 'Cat II', color: 'orange' }; // or 'yellow'
      }
      if (expcateg == 3) {
        return { name: 'Cat III', color: 'red' };
      }
      return { name: 'Unknown', color: 'gray' }; // Default case
    },
    exportToExcel() {
      // Ensure you are exporting only the filtered patients
      const patientData = this.filteredPatients.map(patient => ({
        "Full Name": this.fullName(patient),
        "Age": this.calculateAge(patient.birthdate),
        "Address": patient.address,
        "Sex at Birth": patient.sex === 'male' ? 'M' : 'F',
        "Contact": `0${patient.contact}`,
        "Date of Exposure": this.formatDate(patient.expdate),
        "Address of Exposure": patient.expplace,
        "Type of Exposure": patient.exptype,
        "Source of Exposure": patient.expsource,
        "Category of Exposure": patient.expcateg,
        "Site of Exposure": patient.expsite,
        "Washing of Bite Wound": patient.wash === 0 ? 'NO' : 'YES',
        "Remaining Schedules": [
          patient.day3 === 0 ? `Day 3: ${this.formatDate(patient.date3)}` : "",
          patient.day7 === 0 ? `Day 7: ${this.formatDate(patient.date7)}` : "",
          patient.day28 === 0 ? `Day 28: ${this.formatDate(patient.date28)}` : ""
        ].filter(Boolean).join(", "),
      }));

      if (patientData.length === 0) {
        Swal.fire('No data to export', 'The filtered list is empty!', 'info');
        return;
      }

      // Create a new worksheet
      const worksheet = XLSX.utils.json_to_sheet(patientData, {
        origin: 'A2', // Start data from row 2 to leave space for the title
      });

      // Add title to the sheet
      XLSX.utils.sheet_add_aoa(worksheet, [["Follow-up Dosage Report"]], { origin: 'A1' });

      // Style the title row
      worksheet['!merges'] = [{ s: { r: 0, c: 0 }, e: { r: 0, c: Object.keys(patientData[0]).length - 1 } }];

      // Adjust column width automatically
      worksheet['!cols'] = Object.keys(patientData[0]).map(() => ({ wch: 20 }));

      // Create a new workbook and append the worksheet
      const workbook = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(workbook, worksheet, "Patients");

      // Write the file and trigger the download
      const excelBuffer = XLSX.write(workbook, { bookType: 'xlsx', type: 'array' });
      const data = new Blob([excelBuffer], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });

      saveAs(data, "Follow-up_Dosages_Report.xlsx");
    },
    exportToExcel2() {
      // Ensure you are exporting only the filtered patients
      const patientData = this.filteredPatients2.map(patient => ({
        "Full Name": this.fullName(patient),
        "Age": this.calculateAge(patient.birthdate),
        "Address": patient.address,
        "Sex at Birth": patient.sex === 'male' ? 'M' : 'F',
        "Contact": `0${patient.contact}`,
        "Date of Exposure": this.formatDate(patient.expdate),
        "Address of Exposure": patient.expplace,
        "Type of Exposure": patient.exptype,
        "Source of Exposure": patient.expsource,
        "Category of Exposure": patient.expcateg,
        "Site of Exposure": patient.expsite,
        "Washing of Bite Wound": patient.wash === 0 ? 'NO' : 'YES',
        "Remaining Schedules": [
          patient.day3 === 0 ? `Day 3: ${this.formatDate(patient.date3)}` : "",
          patient.day7 === 0 ? `Day 7: ${this.formatDate(patient.date7)}` : "",
          patient.day28 === 0 ? `Day 28: ${this.formatDate(patient.date28)}` : ""
        ].filter(Boolean).join(", "),
      }));

      if (patientData.length === 0) {
        Swal.fire('No data to export', 'The filtered list is empty!', 'info');
        return;
      }

      // Create a new worksheet
      const worksheet = XLSX.utils.json_to_sheet(patientData, {
        origin: 'A2', // Start data from row 2 to leave space for the title
      });

      // Add title to the sheet
      XLSX.utils.sheet_add_aoa(worksheet, [["Follow-up Dosage Report"]], { origin: 'A1' });

      // Style the title row
      worksheet['!merges'] = [{ s: { r: 0, c: 0 }, e: { r: 0, c: Object.keys(patientData[0]).length - 1 } }];

      // Adjust column width automatically
      worksheet['!cols'] = Object.keys(patientData[0]).map(() => ({ wch: 20 }));

      // Create a new workbook and append the worksheet
      const workbook = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(workbook, worksheet, "Patients");

      // Write the file and trigger the download
      const excelBuffer = XLSX.write(workbook, { bookType: 'xlsx', type: 'array' });
      const data = new Blob([excelBuffer], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });

      saveAs(data, "Follow-up_Dosages_Report.xlsx");
    },
    fetchAvailableUsers() {
      axios.get('http://127.0.0.1:8000/api/user')
        .then(response => {
          // Store the fetched users in availableUsers
          this.availableUsers = response.data;
        })
        .catch(error => {
          console.error('Error fetching available users:', error);
        });
    },
    userFullName(user) {
      return `${user.fname} ${user.lname}`;
    },
    matchesSearchQuery(patient) {
      const query = this.searchQuery.toLowerCase();
      return (
        this.fullName(patient).toLowerCase().includes(query) ||
        patient.address.toLowerCase().includes(query) ||
        patient.contact.toString().includes(query)
      );
    },
    matchesSearchQuery2(patient) {
      const query = this.searchQuery2.toLowerCase();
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
      Swal.fire({
        title: 'Provide Vaccination Record',
        text: `Are you sure you want to provide a vaccination record for ${patient.fname}?`,
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes, provide record!'
      }).then((result) => {
        if (result.isConfirmed) {
          this.showEditModal = true; // Show the edit modal after confirmation
          this.editedPatient = { ...patient };
        }
      });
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
      Swal.fire({
        title: 'Confirm Update',
        text: 'Are you sure you want to update this record?',
        icon: 'question',
        showCancelButton: true,
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33',
        confirmButtonText: 'Yes, update it!'
      }).then((result) => {
        if (result.isConfirmed) {
          const payload = {
            expcateg: this.editedPatient.expcateg,
          };
          axios.put(`http://127.0.0.1:8000/api/record/${this.editedPatient.vacc_id}`, payload)
            .then(response => {
              console.log('expcateg updated successfully:', response.data);
              axios.put(`http://127.0.0.1:8000/api/inventory/use/1`)
                .then(stockResponse => {
                  console.log('Stock decreased successfully:', stockResponse.data);
                })
                .catch(error => {
                  console.error('Error decreasing stock:', error);
                });
              if (this.editedPatient.booster == 1) {
                axios.put(`http://127.0.0.1:8000/api/boost/${this.editedPatient.vacc_id}`)
                  .then(statusResponse => {
                    console.log('Status updated to 4:', statusResponse.data);
                    this.showEditModal = false;
                    this.fetchPatients(); 
                  })
                  .catch(error => {
                    console.error('Error updating status:', error);
                  });
              } else {
                this.showEditModal = false;
                this.fetchPatients();
              }
            })
            .catch(error => {
              console.error('Error updating expcateg:', error);
            });
        }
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
  font-family: 'Quicksand', sans-serif;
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

.badge.green {
  background-color: #28a745;
  color: white;
}

.badge.yellow-orange {
  background-color: #ffae42;
  color: black;
}

.badge.red {
  background-color: #dc3545;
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
  z-index: 1000;
left: 0;
top: 0;
width: 100%;
height: 100%;
background-color: rgba(0, 0, 0, 0.5);
  animation: fadeIn 0.3s ease;
}

.modal-content {
background-color: #fff;
  border-radius: 12px;
  width: 90%;
  max-width: 800px;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  animation: slideIn 0.3s ease;
}

.modal-header {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
  color: white;
  padding: 1.5rem;
  border-top-left-radius: 12px;
  border-top-right-radius: 12px;
  position: sticky;
  top: 0;
  z-index: 1;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
  text-align: center;
}

.modal-body {
  padding: 2rem;
}

.modal-footer {
  padding: 1.5rem;
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  border-top: 1px solid #e0e0e0;
  position: sticky;
  bottom: 0;
  background: white;
  border-bottom-left-radius: 12px;
  border-bottom-right-radius: 12px;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #333;
  font-size: 0.95rem;
}

.form-group input,
.form-group select {
width: 100%;
  padding: 0.75rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: #169d53;
  box-shadow: 0 0 0 3px rgba(22, 157, 83, 0.1);
}

.required {
  color: #dc3545;
  margin-left: 0.25rem;
}

.submit-button,
.cancel-button {
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
cursor: pointer;
  transition: all 0.3s ease;
}

.submit-button {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
color: white;
border: none;
}

.submit-button:hover {
  background: linear-gradient(135deg, #0f6c44 0%, #0a4e31 100%);
  transform: translateY(-1px);
}

.cancel-button {
  background: linear-gradient(135deg, #dc3545 0%, #c82333 100%);
color: white;
border: none;
  box-shadow: 0 2px 4px rgba(220, 53, 69, 0.15);
  font-weight: 600;
  letter-spacing: 0.5px;
}

.cancel-button:hover {
  background: linear-gradient(135deg, #c82333 0%, #bd2130 100%);
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(220, 53, 69, 0.2);
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideIn {
  from {
    transform: translateY(-20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.text-info {
  background-color: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
}

.text-info div {
  margin-bottom: 0.5rem;
  font-size: 0.95rem;
  color: #333;
}

.id-info {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e0e0e0;
}

.fa-check {
  color: #28a745;
  margin-left: 0.5rem;
}

/* Pagination Styles */
.pagination {
  margin-top: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px; /* Spacing between pagination buttons */
  width: 100%; /* Ensures it takes full width of container */
  margin-bottom: 20px;
}

.pagination button {
  padding: 8px 12px;
  border: none;
  background-color: #188754;
  color: white;
  cursor: pointer;
  border-radius: 5px;
  transition: background-color 0.3s ease;
}

.pagination button:hover {
  background-color: #d6f6d5; /* Darker blue on hover */
}

.pagination button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.pagination span {
  margin: 0 10px;
  font-size: 1rem;
}

.title-container {
display: flex;
align-items: center;
font-family: 'Product Sans', sans-serif;
}

.title-container i {
margin-right: 20px; /* Adjust this value as needed */
}

.title {
margin-left: 10px; 
}

.patients-tables-container {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  margin-left: 2%;
  margin-right: 0.5%;
}

.table-container {
  flex: 1;
  overflow-x: auto;
  width: 100%;
}
.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}
table {
  width: 100%;
  border-collapse: collapse;
}

.form-columns {
display: flex;
}

.form-column {
flex: 1;
padding-right: 20px;
font-family: 'Product Sans', sans-serif;
}

.form-columns {
display: flex;
font-family: 'Product Sans', sans-serif;
}

.form-column {
flex: 1;
padding-right: 20px;
font-family: 'Product Sans', sans-serif;
}

.form-group {
margin-bottom: 20px;
font-family: 'Product Sans', sans-serif;
}

.label {
font-weight: bold;
margin-bottom: 5px;
display: block;
font-family: 'Product Sans', sans-serif;
}

input[type="text"],
input[type="email"],
input[type="password"],
select {
width: 100%;
padding: 10px;
border: 1px solid #ccc;
border-radius: 5px;
box-sizing: border-box;
  font-family: 'Quicksand', sans-serif;
}

select {
appearance: none;
-webkit-appearance: none;
-moz-appearance: none;
background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="%23333" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="6 9 12 15 18 9"></polygon></svg>');
background-repeat: no-repeat;
background-position: right 10px center;
background-size: 14px;
}

input[type="date"] {
width: 100%;
padding: 10px;
border: 1px solid #ccc;
border-radius: 5px;
box-sizing: border-box;
appearance: none;
font-family: 'Product Sans', sans-serif;
}

.button-group {
display: flex;
justify-content: flex-end;
margin-top: 20px;
font-family: 'Product Sans', sans-serif;
}

.cancel-button,
.submit-button {
padding: 10px 20px;
border: none;
border-radius: 5px;
cursor: pointer;
transition: background-color 0.3s;
font-family: 'Product Sans', sans-serif;
}

.cancel-button {
background-color: #ccc;
color: #333;
font-family: 'Product Sans', sans-serif;
}

.submit-button {
background-color: #188754;
color: white;
font-family: 'Product Sans', sans-serif;
}

.submit-button:hover {
background-color: #0f6c44;
}
table {
width: 100%;
border-collapse: collapse;
font-family: 'Product Sans', sans-serif;
}

th,
td {
  border: 1px solid #ccc;
  padding: 8px;
  text-align: center;
}

th {
background-color: #169d53;
color: white;
}

.button-group {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e0e0e0;
}

.modal-button {
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  border: none;
  min-width: 120px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.modal-button.submit {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
  color: white;
  border: none;
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.2);
}

.modal-button.submit:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(22, 157, 83, 0.3);
  background: linear-gradient(135deg, #1ab75f 0%, #128a54 100%);
}

.modal-button.cancel {
  background: linear-gradient(135deg, #dc3545 0%, #c82333 100%);
  color: white;
  border: none;
  box-shadow: 0 2px 4px rgba(220, 53, 69, 0.2);
}

.modal-button.cancel:hover {
  background: linear-gradient(135deg, #c82333 0%, #bd2130 100%);
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(220, 53, 69, 0.3);
}

/* Form Styles */
.form-group select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' fill='%23666' viewBox='0 0 16 16'%3E%3Cpath d='M7.247 11.14L2.451 5.658C1.885 5.013 2.345 4 3.204 4h9.592a1 1 0 0 1 .753 1.659l-4.796 5.48a1 1 0 0 1-1.506 0z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 1rem center;
  padding-right: 2.5rem;
  color: #444;
}

.form-group select option:first-child {
  color: #666;
}

.form-group select option {
  color: #333;
}

.form-group input[type="date"] {
  color: #444;
}

.form-group input[type="date"]::-webkit-calendar-picker-indicator {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' fill='%23666' viewBox='0 0 16 16'%3E%3Cpath d='M4 1h8a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V3a2 2 0 0 1 2-2zm0 1a1 1 0 0 0-1 1v10a1 1 0 0 0 1 1h8a1 1 0 0 0 1-1V3a1 1 0 0 0-1-1H4z'/%3E%3Cpath d='M4 2h8v2H4V2zm0 3h8v7H4V5z'/%3E%3C/svg%3E");
  cursor: pointer;
}

@media (max-width: 768px) {
  .button-group {
    flex-direction: column-reverse;
    gap: 0.75rem;
  }
  
  .modal-button {
    width: 100%;
  }
}
</style>