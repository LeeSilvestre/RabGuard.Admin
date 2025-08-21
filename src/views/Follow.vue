<template>
  <div class="top-container">
    <div class="header-content">
      <div class="title-section">
        <i class="fas fa-procedures"></i>
        <h1>Other Schedules</h1>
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
    <div class="date-filter">
      <input 
        type="date" 
        v-model="selectedDate"
        :min="minDate"
          class="date-input"
        @change="filterRecords"
      />
    </div>
      <div class="action-section">
        <button @click="exportToExcel" class="action-button">
          <i class="fas fa-file-export"></i>
          Export to Excel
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
        <th>ADDRESS</th>
        <th>SEX AT BIRTH</th>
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
        <td>{{ patient.address }}</td>
        <td>{{ patient.sex === 'male' ? 'M' : 'F' }}</td>
        <td>0{{ patient.contact }}</td>
        <td :style="{ color: getCategoryName(patient.expcateg).color }">
          {{ getCategoryName(patient.expcateg).name }}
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

  <!--EDIT MODAL-->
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
  <!--ADD MODAL-->
  <div class="modal" v-if="showAddModal">
  <div class="modal-content">
    <h2>Add New Patient</h2>
    <div class="form-columns">
      <!-- Left Column -->
      <div class="form-column">
        <div class="form-group">
          <label for="fname">User ID</label>
          <input type="text" id="fname" v-model="newPatient.user_id" required>
        </div>

        <div class="form-group">
          <label for="lname">Date of Exposure</label>
          <input type="text" id="lname" v-model="newPatient.expdate" required>
        </div>

        <div class="form-group">
          <label for="sex">Address of Exposure</label>
          <input type="text" id="address" v-model="newPatient.expplace" required>
        </div>

        <div class="form-group">
          <label for="sex">Source of Exposure</label>
          <input type="text" id="address" v-model="newPatient.expsource" required>
        </div>
      </div>

      <!-- Right Column -->
      <div class="form-column">
        <div class="form-group">
          <label for="address">Type of Exposure</label>
          <input type="text" id="address" v-model="newPatient.exptype" required>
        </div>

        <div class="form-group">
          <label for="email">Site of Exposure</label>
          <input type="email" id="email" v-model="newPatient.expsite" required>
        </div>
        <div class="form-group">
          <label for="mname">Wash</label>
          <input type="text" id="mname" v-model="newPatient.wash">
        </div>
      </div>
    </div>

    <div class="button-group">
      <button class="cancel-button" @click="showAddModal = false">Cancel</button>
      <button type="submit" @click=submitForm class="submit-button">Submit</button>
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
      patients: [],
      showAddModal: false,
      showEditModal: false,
      selectedDate: "",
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
      }
    };
  },
  mounted() {
    this.fetchPatients();
    this.selectedDate = this.minDate;
  },
  computed: {
    minDate() {
      const today = new Date();
      today.setDate(today.getDate() + 1); // Tomorrow
      return today.toISOString().split("T")[0]; // Format as YYYY-MM-DD
    },
    filteredPatients() {
      return this.patients.filter(patient => {
        return (
          (patient.status == 5 || patient.status == 3 || patient.status == 1) &&
          this.matchesSearchQuery(patient) &&
          (patient.date3 == this.selectedDate ||
          patient.date7 === this.selectedDate ||
          patient.date28 === this.selectedDate)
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

.date-input {
  height: 42px;
  padding: 0 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  background-color: #f8f9fa;
  transition: all 0.3s ease;
}

.date-input:focus {
  outline: none;
  border-color: #169d53;
  background-color: white;
  box-shadow: 0 0 0 3px rgba(22, 157, 83, 0.1);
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
font-family: 'Product Sans', sans-serif;
}

.modal-content {
background-color: #fff;
padding: 20px;
border-radius: 8px;
box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
  max-width: 600px;
width: 90%;
font-family: 'Product Sans', sans-serif;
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
background-color: #ccc;
color: #333;
  font-weight: 600;
  transition: all 0.3s ease;
}

.submit-button {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  background-color: #169d53;
color: white;
  font-weight: 600;
  transition: all 0.3s ease;
}

.submit-button:hover {
background-color: #0f6c44;
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.2);
}

.green-check {
  color: #169d53;
  margin-left: 0.5rem;
}
</style>