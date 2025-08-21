<template>
  <div class="top-container">
    <div class="header-content">
      <div class="title-section">
        <i class="fas fa-history"></i>
        <h1>History</h1>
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
        </div>

    <div class="table-container">
      <div class="table-wrapper">
        <table v-if="paginatedPatients2.length > 0">
    <thead>
      <tr>
        <th>NO.</th>
        <th>NAME</th>
        <th>ADDRESS</th>
        <th>CATEGORY</th>
        <th>VACCINE RECORD</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(patient, index) in paginatedPatients2" :key="index">
        <td>{{ index + 1 }}</td>
        <td>{{ fullName(patient) }}</td>
        <td>{{ patient.address }}</td>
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
      <div class="pagination-container" v-if="totalPages2 > 1">
        <button 
          class="pagination-button" 
          :disabled="currentPage2 === 1"
          @click="prevPage2"
        >
          Previous
    </button>
        <span class="page-info">Page {{ currentPage2 }} of {{ totalPages2 }}</span>
        <button 
          class="pagination-button" 
          :disabled="currentPage2 === totalPages2"
          @click="nextPage2"
        >
          Next
    </button>
  </div>
</div>
</div>

  <!-- View Modal -->
  <div class="modal" v-if="showViewModal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>{{viewPatient.fname}} {{ viewPatient.lname }}'s Vaccine Record</h2>
            </div>
      <div class="modal-body">
        <div class="info-section">
          <div class="info-card">
            <div class="info-card-header">
              <i class="fas fa-user-circle"></i>
              <h3>Personal Information</h3>
        </div>
            <div class="info-card-content">
              <div class="info-item">
                <span class="info-label">Age:</span>
                <span class="info-value">{{ calculateAge(viewPatient.birthdate) }}</span>
      </div>
              <div class="info-item">
                <span class="info-label">Address:</span>
                <span class="info-value">{{ viewPatient.address }}</span>
      </div>
              <div class="info-item">
                <span class="info-label">Sex at Birth:</span>
                <span class="info-value">{{ viewPatient.sex === 'male' ? 'M' : 'F' }}</span>
    </div>
              <div class="info-item">
                <span class="info-label">Contact:</span>
                <span class="info-value">0{{ viewPatient.contact }}</span>
  </div>
            </div>
        </div>

          <div class="info-card">
            <div class="info-card-header">
              <i class="fas fa-clipboard-list"></i>
              <h3>Exposure Details</h3>
            </div>
            <div class="info-card-content">
              <div class="info-item">
                <span class="info-label">Date:</span>
                <span class="info-value">{{ formatDate(viewPatient.expdate) }}</span>
            </div>
              <div class="info-item">
                <span class="info-label">Location:</span>
                <span class="info-value">{{ viewPatient.expplace }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">Type:</span>
                <span class="info-value">{{ viewPatient.exptype }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">Source:</span>
                <span class="info-value">{{ viewPatient.expsource }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">Site:</span>
                <span class="info-value">{{ viewPatient.expsite }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">Wound Washed:</span>
                <span class="info-value">{{ viewPatient.wash === 0 ? 'NO' : 'YES' }}</span>
              </div>
              <div class="info-item">
                <span class="info-label">Category:</span>
                <span class="info-value" :class="'category-' + viewPatient.expcateg">
                  Category {{ viewPatient.expcateg }}
                </span>
              </div>
        </div>
      </div>

          <div class="info-card">
            <div class="info-card-header">
              <i class="fas fa-calendar-check"></i>
              <h3>Vaccination Schedule</h3>
      </div>
            <div class="info-card-content">
              <div v-if="viewPatient.booster === 1">
                <div class="schedule-item completed">
                  <div class="schedule-info">
                    <span class="schedule-day">Booster</span>
                    <span class="schedule-date">{{ formatDate(viewPatient.boost_date) }}</span>
    </div>
                  <i class="fas fa-check-circle"></i>
  </div>
        </div>
              <div v-else>
                <div class="schedule-item completed">
                  <div class="schedule-info">
                    <span class="schedule-day">Day 0</span>
                    <span class="schedule-date">{{ formatDate(viewPatient.date0) }}</span>
          </div>
                  <i class="fas fa-check-circle"></i>
          </div>
                <div class="schedule-item" :class="{ completed: viewPatient.day3 === 1 }">
                  <div class="schedule-info">
                    <span class="schedule-day">Day 3</span>
                    <span class="schedule-date">{{ formatDate(viewPatient.date3) }}</span>
        </div>
                  <i class="fas fa-check-circle"></i>
            </div>
                <div class="schedule-item" :class="{ completed: viewPatient.day7 === 1 }">
                  <div class="schedule-info">
                    <span class="schedule-day">Day 7</span>
                    <span class="schedule-date">{{ formatDate(viewPatient.date7) }}</span>
          </div>
                  <i class="fas fa-check-circle"></i>
        </div>
                <div class="schedule-item" :class="{ completed: viewPatient.day28 === 1 }">
                  <div class="schedule-info">
                    <span class="schedule-day">Day 28</span>
                    <span class="schedule-date">{{ formatDate(viewPatient.date28) }}</span>
            </div>
                  <i class="fas fa-check-circle"></i>
                </div>
              </div>
            </div>
          </div>
      </div>
      </div>
      <div class="modal-footer">
        <button class="modal-button cancel" @click="showViewModal = false">
          <i class="fas fa-times"></i>
          Close
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import Swal from 'sweetalert2';
import axios from 'axios';
export default {
  name: 'NewPatients',
  data() {
    return {
      patients: [],
      showAddModal: false,
      showEditModal: false,
      showViewModal: false,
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
        wash: '',
        day3: 0,
        day7: 0,
        day28: 0,
        booster: '',
        boost_date: ''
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
        wash: '',
        day3: 0,
        day7: 0,
        day28: 0,
        booster: '',
        boost_date: ''
      },
      currentPage: 1,
      currentPage2: 1,
      rowsPerPage: 10,
      searchQuery: '',
      searchQuery2: '',
    };
  },
  mounted() {
    this.fetchPatients();
  },
  computed: {
    filteredPatients() {
      return this.patients.filter(patient => patient.status == 4 && this.matchesSearchQuery(patient))
      .sort((a, b) => {
        return new Date(b.is_done) - new Date(a.is_done);
      });
    },
    filteredPatients2() {
      return this.patients.filter(patient => patient.status == 4 && this.matchesSearchQuery(patient))
      .sort((a, b) => {
        return new Date(b.is_done) - new Date(a.is_done);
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
      return this.filteredPatients.slice(start, end);
    },
    totalPages() {
      return Math.max(1, Math.ceil(this.filteredPatients.length / this.rowsPerPage));
    },
    totalPages2() {
      return Math.max(1, Math.ceil(this.filteredPatients2.length / this.rowsPerPage));
    },
    isUpdateEnabled() {
      let isActive = false;
      if (this.editedPatient.day3 === true) {
        isActive = true;
        console.log('Day 3 is active');
      } else if (this.editedPatient.day7 === true) {
        isActive = true;
        console.log('Day 7 is active');
      } else if (this.editedPatient.day28 === true) {
        isActive = true;
        console.log('Day 28 is active');
      } else {
        console.log('No active day');
      }
      console.log('Active checkbox status:', isActive);
      return isActive;
      },
  },
  methods: {
    matchesSearchQuery(patient) {
      const query = this.searchQuery.toLowerCase();
      return (
        this.fullName(patient).toLowerCase().includes(query) ||
        patient.address.toLowerCase().includes(query) ||
        patient.contact.toString().includes(query)
      );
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
        return { name: 'No Dosage', color: 'green' };
      }
      if (booster == 1) {
        return { name: 'Booster', color: 'orange' }; // or 'yellow'
      }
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
    getPatientImage(userPhoto) {
      try {
        return require(`../assets/${userPhoto}`);
      } catch (e) {
        return require('../assets/profile.jpg');
      }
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
      axios.post('http://127.0.0.1:8000/api/record', this.newPatient)
        .then(response => {
          console.log('Record added successfully:', response.data);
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
          console.error('Error adding record:', error);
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
      // Show confirmation dialog
      Swal.fire({
          title: 'Are you sure?',
          text: "You won't be able to revert this!",
          icon: 'warning',
          showCancelButton: true,
          confirmButtonColor: '#3085d6',
          cancelButtonColor: '#d33',
          confirmButtonText: 'Yes, update it!',
          cancelButtonText: 'No, cancel!',
      }).then((result) => {
          if (result.isConfirmed) {
              // Proceed with the update if confirmed
              const updatedData = {
                  expcateg: this.editedPatient.expcateg,
                  day3: this.editedPatient.day3 ? 1 : 0,
                  day7: this.editedPatient.day7 ? 1 : 0,
                  day28: this.editedPatient.day28 ? 1 : 0,
                  status: 3
              };
              
              axios.put(`http://127.0.0.1:8000/api/record/${this.editedPatient.vacc_id}`, updatedData)
                  .then(response => {
                      console.log('Record updated successfully:', response.data);
                      this.showEditModal = false;
                      this.fetchPatients();
                      Swal.fire(
                          'Updated!',
                          'The record has been updated.',
                          'success'
                      );
                  })
                  .catch(error => {
                      console.error('Error updating record:', error);
                      Swal.fire(
                          'Error!',
                          'There was an error updating the record.',
                          'error'
                      );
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

.table-container {
  border: 1px solid #169d53;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  background: white;
  display: flex;
  flex-direction: column;
  height: auto;
}

.table-wrapper {
  flex: 1;
  overflow: auto;
  position: relative;
  scrollbar-width: thin; /* For Firefox */
  scrollbar-color: #169d53 #f0f0f0; /* For Firefox */
}

/* Custom scrollbar for Webkit browsers (Chrome, Safari, Edge) */
.table-wrapper::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

.table-wrapper::-webkit-scrollbar-track {
  background: #f0f0f0;
  border-radius: 4px;
}

.table-wrapper::-webkit-scrollbar-thumb {
  background: #169d53;
  border-radius: 4px;
  transition: background-color 0.3s ease;
}

.table-wrapper::-webkit-scrollbar-thumb:hover {
  background: #0f6c44;
}

/* Hide scrollbar corners */
.table-wrapper::-webkit-scrollbar-corner {
  background: transparent;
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
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE and Edge */
}

.modal-content::-webkit-scrollbar {
  display: none; /* Chrome, Safari, Opera */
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
  overflow-y: auto;
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE and Edge */
}

.modal-body::-webkit-scrollbar {
  display: none; /* Chrome, Safari, Opera */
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

.info-section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.info-card {
  background: white;
  border-radius: 12px;
  border: 1px solid #e0e0e0;
  overflow: hidden;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.info-card:hover {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transform: translateY(-2px);
}

.info-card-header {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
  color: white;
  padding: 1rem 1.5rem;
display: flex;
align-items: center;
  gap: 0.75rem;
}

.info-card-header i {
  font-size: 1.25rem;
}

.info-card-header h3 {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 600;
}

.info-card-content {
  padding: 1.5rem;
  display: grid;
  gap: 1rem;
  background-color: #f8f9fa;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  background: white;
  border-radius: 6px;
  border: 1px solid #e9ecef;
}

.info-label {
  font-weight: 600;
  color: #495057;
  min-width: 100px;
}

.info-value {
  color: #212529;
}

.category-1 {
  color: #28a745;
  font-weight: 600;
}

.category-2 {
  color: #ffc107;
  font-weight: 600;
}

.category-3 {
  color: #dc3545;
  font-weight: 600;
}

.schedule-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem;
  background: white;
  border-radius: 8px;
  border: 1px solid #e9ecef;
  margin-bottom: 0.5rem;
  opacity: 0.7;
}

.schedule-item.completed {
  opacity: 1;
  border-color: #28a745;
  background: #f8fff9;
}

.schedule-info {
display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.schedule-day {
  font-weight: 600;
  color: #495057;
}

.schedule-date {
  color: #6c757d;
  font-size: 0.9rem;
}

.schedule-item i {
  font-size: 1.25rem;
  color: #dee2e6;
}

.schedule-item.completed i {
  color: #28a745;
}

@media (max-width: 768px) {
  .info-card-content {
    grid-template-columns: 1fr;
  }
  
  .info-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }
  
  .info-label {
    min-width: auto;
  }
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
</style>