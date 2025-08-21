<template>
  <div class="top-container">
    <div class="header-content">
      <div class="title-section">
        <i class="fas fa-users"></i>
        <h1>Patient Management</h1>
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
        >
    </div>
    </div>
    <div class="action-section">
      <button class="add-button" @click="showAddModal = true">
        <i class="fas fa-user-plus"></i>
        Create Patient Account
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
          <th>SEX AT BIRTH</th>
          <th>AGE</th>
          <th>CONTACT NUMBER</th>
          <th>EDIT</th>
        </tr>
      </thead>
      <tbody>
          <tr v-for="(patient, index) in paginatedPatients" :key="patient.id">
            <td>{{ (currentPage - 1) * itemsPerPage + index + 1 }}</td>
          <td>{{ fullName(patient) }}</td>
          <td>{{ patient.address }}</td>
          <td>{{ patient.sex === 'male' ? 'M' : 'F' }}</td>
          <td>{{ calculateAge(patient.birthdate) }}</td>
          <td>0{{ patient.contact }}</td>
          <td>
            <button class="edit-button" @click="editPatient(patient)">Edit</button>
          </td>
        </tr>
      </tbody>
    </table>
      <div v-else class="no-results">
        <div class="no-results-content">
          <i class="fas fa-search"></i>
          <h3>No Patients Found</h3>
          <p>{{ searchQuery ? 'Try adjusting your search or filters' : 'No patients have been added yet' }}</p>
          <button v-if="!searchQuery" class="add-button-small" @click="showAddModal = true">
            <i class="fas fa-user-plus"></i>
            Add New Patient
          </button>
        </div>
      </div>
    </div>
    <div class="pagination-container" v-if="totalPages > 1">
      <button 
        class="pagination-button" 
        :disabled="currentPage === 1"
        @click="currentPage--"
      >
        Previous
      </button>
      <span class="page-info">Page {{ currentPage }} of {{ totalPages }}</span>
      <button 
        class="pagination-button" 
        :disabled="currentPage === totalPages"
        @click="currentPage++"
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
        <h2>Edit Patient Account</h2>
      </div>
      <div class="modal-body">
        <div class="form-grid">
          <div class="form-group">
            <label for="edited-fname">First Name <span class="required">*</span></label>
            <input type="text" id="edited-fname" v-model="editedPatient.fname" required>
          </div>

          <div class="form-group">
            <label for="edited-mname">Middle Name</label>
            <input type="text" id="edited-mname" v-model="editedPatient.mname">
          </div>

          <div class="form-group">
            <label for="edited-lname">Last Name <span class="required">*</span></label>
            <input type="text" id="edited-lname" v-model="editedPatient.lname" required>
        </div>

          <div class="form-group">
            <label for="edited-extension">Suffix</label>
            <select id="edited-extension" v-model="editedPatient.extension">
              <option value="">None</option>
              <option value="Jr.">Jr.</option>
              <option value="Sr.">Sr.</option>
              <option value="I">I</option>
              <option value="II">II</option>
              <option value="III">III</option>
              <option value="IV">IV</option>
              <option value="V">V</option>
            </select>
          </div>

          <div class="form-group">
            <label for="edited-address">Address (in Olongapo) <span class="required">*</span></label>
            <select id="edited-address" v-model="editedPatient.address" required>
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
            <label for="edited-contact">Contact Number <span class="required">*</span></label>
            <input type="text" id="edited-contact" v-model="editedPatient.contact" required>
          </div>  
        </div>
      </div>
      <div class="modal-footer">
        <button class="cancel-button" @click="showEditModal = false">Cancel</button>
        <button type="submit" @click="submitEdit" class="submit-button">Update</button>
      </div>
    </div>
  </div>
  <!--ADD MODAL-->
 <div class="modal" v-if="showAddModal">
  <div class="modal-content">
        <div class="modal-header">
          <h2>New Patient Account</h2>
        </div>
        <div class="modal-body">
        <div class="form-grid">
          <div class="form-group">
            <label for="fname">First Name <span class="required">*</span></label>
              <input type="text" id="fname" v-model="newPatient.fname" required placeholder="Enter first name">
            <span class="error-message" v-if="errors.fname">{{ errors.fname }}</span>
          </div>
      
          <div class="form-group">
            <label for="mname">Middle Name</label>
              <input type="text" id="mname" v-model="newPatient.mname" placeholder="Enter middle name">
          </div>
      
          <div class="form-group">
            <label for="lname">Last Name <span class="required">*</span></label>
              <input type="text" id="lname" v-model="newPatient.lname" required placeholder="Enter last name">
            <span class="error-message" v-if="errors.lname">{{ errors.lname }}</span>
          </div>
      
          <div class="form-group">
            <label for="extension">Suffix</label>
            <select id="extension" v-model="newPatient.extension">
                <option value="">Select suffix</option>
              <option value="Jr.">Jr.</option>
              <option value="Sr.">Sr.</option>
              <option value="I">I</option>
              <option value="II">II</option>
              <option value="III">III</option>
              <option value="IV">IV</option>
              <option value="V">V</option>
            </select>
          </div>
      
          <div class="form-group">
            <label for="sex">Sex at Birth <span class="required">*</span></label>
            <select id="sex" v-model="newPatient.sex" required>
                <option value="">Select Sex</option>
                <option value="Male">Male</option>
                <option value="Female">Female</option>
            </select>
              <span class="error-message" v-if="errors.sex">{{ errors.sex }}</span>
          </div>
      
          <div class="form-group">
            <label for="contact">Contact Number <span class="required">*</span></label>
              <input type="text" id="contact" v-model="newPatient.contact" required placeholder="Enter contact number (e.g., 09XX XXX XXXX)">
            <span class="error-message" v-if="errors.contact">{{ errors.contact }}</span>
          </div>

          <div class="form-group">
              <label for="address">Address (in Olongapo) <span class="required">*</span></label>
              <select id="address" v-model="newPatient.address" required>
                <option value="">Select address</option>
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
              <span class="error-message" v-if="errors.address">{{ errors.address }}</span>
          </div>
      
          <div class="form-group">
            <label for="birthdate">Birthdate <span class="required">*</span></label>
              <input type="date" id="birthdate" v-model="newPatient.birthdate" required placeholder="Select birthdate">
            <span class="error-message" v-if="errors.birthdate">{{ errors.birthdate }}</span>
          </div>
      
          <div class="form-group">
            <label for="email">Email <span class="required">*</span></label>
              <input type="email" id="email" v-model="newPatient.email" required placeholder="Enter email address">
            <span class="error-message" v-if="errors.email">{{ errors.email }}</span>
          </div>
          
          <div class="form-group">
            <label for="username">Username <span class="required">*</span></label>
              <input type="text" id="username" v-model="newPatient.username" required placeholder="Choose a username">
            <span class="error-message" v-if="errors.username">{{ errors.username }}</span>
          </div>

          <div class="form-group">
            <label for="password">Password <span class="required">*</span></label>
              <input type="password" id="password" v-model="newPatient.password" required placeholder="Enter password (min. 8 characters with special char)">
            <span class="error-message" v-if="errors.password">{{ errors.password }}</span>
          </div>

          <div class="form-group">
            <label for="repassword">Re-Enter Password <span class="required">*</span></label>
              <input type="password" id="repassword" v-model="newPatient.repassword" required placeholder="Re-enter your password">
            <span class="error-message" v-if="errors.repassword">{{ errors.repassword }}</span>
            </div>
          </div>
        </div>
  
      <div class="modal-footer">
        <button class="cancel-button" @click="showAddModal = false">Cancel</button>
        <button type="submit" @click="validateForm" class="submit-button">Submit</button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'PatientsList',
  data() {
    return {
      patients: [],
      showAddModal: false,
      showEditModal: false,
      searchQuery: '',
      currentPage: 1,
      itemsPerPage: 10,
      newPatient: { 
        fname: '',
        mname: '',
        lname: '',
        extension: '',
        address: '',
        sex: '',
        birthdate: '',
        contact: '',
        email: '',
        password: '',
        username: '',
        repassword: ''
      },
      editedPatient: {
        user_id: '',
        fname: '',
        mname: '',
        lname: '',
        extension: '',
        address: '',
        sex: '',
        contact: ''
      },
      errors: {} 
    };
  },
  mounted() {
    this.fetchPatients();
  },
  computed: {
    filteredPatients() {
      return this.patients.filter(patient => patient.is_verified == 1 && this.matchesSearchQuery(patient));
    },
    totalPages() {
      return Math.ceil(this.filteredPatients.length / this.itemsPerPage);
    },
    paginatedPatients() {
      const start = (this.currentPage - 1) * this.itemsPerPage;
      const end = start + this.itemsPerPage;
      return this.filteredPatients.slice(start, end);
    }
  },
  watch: {
    searchQuery() {
      this.currentPage = 1; // Reset to first page when search query changes
    }
  },
  methods: {
    validateForm() {
      this.errors = {}; // Clear previous errors

      // Required field checks with specific messages
      if (!this.newPatient.fname?.trim()) this.errors.fname = "First name is required.";
      if (!this.newPatient.lname?.trim()) this.errors.lname = "Last name is required.";
      if (!this.newPatient.sex) this.errors.sex = "Sex is required.";
      if (!this.newPatient.address) this.errors.address = "Address is required.";
      if (!this.newPatient.birthdate) this.errors.birthdate = "Birthdate is required.";
      if (!this.newPatient.email?.trim()) this.errors.email = "Email is required.";
      if (!this.newPatient.username?.trim()) this.errors.username = "Username is required.";
      if (!this.newPatient.password) this.errors.password = "Password is required.";
      if (!this.newPatient.repassword) this.errors.repassword = "Please confirm your password.";

      // Contact number validation
      if (!this.newPatient.contact) {
        this.errors.contact = "Contact number is required.";
      } else {
        const contactNum = this.newPatient.contact.toString();
        if (!/^09\d{9}$/.test(contactNum)) {
          this.errors.contact = "Contact number must start with '09' and be 11 digits long.";
        }
      }

      // Email format validation
      if (this.newPatient.email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(this.newPatient.email)) {
        this.errors.email = "Please enter a valid email address.";
      }

      // Username validation (alphanumeric and underscore only)
      if (this.newPatient.username && !/^[a-zA-Z0-9_]+$/.test(this.newPatient.username)) {
        this.errors.username = "Username can only contain letters, numbers, and underscores.";
      }

      // Password validation (at least 8 characters with one special character)
      const passwordRegex = /^(?=.*[!@#$%^&*])[A-Za-z\d!@#$%^&*]{8,}$/;
      if (this.newPatient.password && !passwordRegex.test(this.newPatient.password)) {
        this.errors.password = "Password must be at least 8 characters and contain at least one special character.";
      }

      // Check if passwords match
      if (this.newPatient.password !== this.newPatient.repassword) {
        this.errors.repassword = "Passwords don't match.";
      }

      // Birthdate validation (must be in the past)
      if (this.newPatient.birthdate) {
        const birthDate = new Date(this.newPatient.birthdate);
        const today = new Date();
        if (birthDate > today) {
          this.errors.birthdate = "Birthdate cannot be in the future.";
        }
      }

      // If no errors, proceed to form submission
      if (Object.keys(this.errors).length === 0) {
        this.submitForm();
      } else {
        // Show error message if there are validation errors
        this.$swal({
          title: 'Validation Error',
          text: 'Please check the form for errors',
          icon: 'error',
          confirmButtonColor: '#dc3545'
        });
      }
    },
  
    matchesSearchQuery(patient) {
      const query = this.searchQuery.toLowerCase();
      return (
        this.fullName(patient).toLowerCase().includes(query) ||
        patient.address.toLowerCase().includes(query) ||
        patient.contact.toString().includes(query)
      );
    },
    calculateAge(birthdate) {
      if (!birthdate) return 'N/A'; // Handle missing or invalid birthdate
      const birthDateObj = new Date(birthdate);
      const today = new Date();
      let age = today.getFullYear() - birthDateObj.getFullYear();
      const monthDiff = today.getMonth() - birthDateObj.getMonth();
      if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDateObj.getDate())) {
        age--;
      }
      return age;
    },
    submitForm() {
      // Format the data before sending
      const formattedData = {
        ...this.newPatient,
        sex: this.newPatient.sex.toLowerCase(), // Convert to lowercase to match backend expectation
        is_verified: 1
      };

      // Debug log
      console.log('Sending data:', formattedData);

      axios.post('http://127.0.0.1:8000/api/user', formattedData)
        .then(response => {
          console.log('Patient added successfully:', response.data);
          this.showAddModal = false;
          this.fetchPatients();
          // Reset form fields
          this.resetFormFields();
          // Show success message
          this.$swal({
            title: 'Success!',
            text: 'Patient account created successfully',
            icon: 'success',
            confirmButtonColor: '#169d53'
          });
        })
        .catch(error => {
          console.error('Error adding patient:', error);
          
          // Handle validation errors
          if (error.response && error.response.status === 422) {
            console.log('Validation errors:', error.response.data);
            
            // Clear previous errors
            this.errors = {};
            
            // Map backend validation errors to form fields
            const validationErrors = error.response.data.errors || {};
            Object.keys(validationErrors).forEach(field => {
              this.errors[field] = validationErrors[field][0];
            });

            // Show error message with details
            this.$swal({
              title: 'Validation Error',
              text: 'Please check the form for errors',
              icon: 'error',
              confirmButtonColor: '#dc3545'
            });
          } else {
            // Show generic error message
            this.$swal({
              title: 'Error',
              text: 'Failed to create patient account. Please try again.',
              icon: 'error',
              confirmButtonColor: '#dc3545'
            });
          }
        });
    },
    fetchPatients() {
      axios.get('http://127.0.0.1:8000/api/user')
        .then(response => {
          this.patients = response.data.sort((a, b) => a.id - b.id);
        })
        .catch(error => {
          console.error('Error fetching patients:', error);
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
      axios.put(`http://127.0.0.1:8000/api/user/${this.editedPatient.user_id}`, this.editedPatient)
        .then(response => {
          console.log('Patient updated successfully:', response.data);
          this.showEditModal = false;
          this.fetchPatients();
        })
        .catch(error => {
          console.error('Error updating patient:', error);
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
        password: '',
        username: ''
      };
    }
  }
}
</script>


<style scoped>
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
  left: 0.8rem;
top: 50%;
transform: translateY(-50%);
  color: #666;
  font-size: 0.9rem;
  pointer-events: none;
}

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

.error-message {
  color: #dc3545;
  font-size: 0.85rem;
  margin-top: 0.25rem;
  display: block;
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

.cancel-button:active {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(220, 53, 69, 0.15);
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

.patients-list-container {
padding: 20px;
margin-left: 14px;
margin-right: 14px;
}

.title-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;

  border-radius: 8px;
margin-bottom: -1.5rem;
  margin-top:-4rem;
  gap: 1.5rem;
}

.search-section {
  flex: 1;
  max-width: 600px;
}

.search-stats {
  margin-top: 0.5rem;
  font-size: 0.85rem;
  color: #666;
}

.search-count {
  font-weight: 500;
}

.action-section {
  display: flex;
  align-items: center;
  height: 42px; /* Match search bar height */
}

.add-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  background-color: #169d53;
color: white;
border: none;
  height: 42px; /* Fixed height to match search bar */
  padding: 0 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.2);
  white-space: nowrap;
}

.add-button i {
  font-size: 1rem;
}

.add-button:hover {
background-color: #0f6c44;
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(22, 157, 83, 0.3);
}

.add-button:active {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.2);
}

.table-container {
  border: 1px solid #169d53;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin: 20px 0;
  background: white;
  display: flex;
  flex-direction: column;
  height: 550px; /* Reduced height from 600px to 450px */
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
  font-family: 'Product Sans', sans-serif;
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
  padding: 12px 8px;
  text-align: center;
  border-bottom: 1px solid #e0e0e0;
}

tbody tr {
  transition: background-color 0.2s ease;
}

tbody tr:hover {
  background-color: #f5f5f5;
}

.table td {
  padding: 12px 8px;
  text-align: center;
  border-bottom: 1px solid #e0e0e0;
}

.edit-button {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
color: white;
border: none;
  padding: 8px 16px;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 500;
cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.15);
}

.edit-button:hover {
  background: linear-gradient(135deg, #0f6c44 0%, #0a4e31 100%);
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(22, 157, 83, 0.2);
}

.edit-button:active {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.15);
}

.pagination-container {
  padding: 20px; /* Increased padding from 15px to 20px */
  background-color: #f8f9fa;
  border-top: 1px solid #e0e0e0;
display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px; /* Increased gap from 15px to 20px */
}

.pagination-button {
  padding: 10px 24px; /* Increased padding from 8px 16px to 10px 24px */
  border: 1px solid #169d53;
  background-color: white;
  color: #169d53;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600; /* Made font weight bolder */
  font-size: 1rem; /* Increased font size */
  transition: all 0.2s ease;
}

.page-info {
  font-size: 1rem; /* Increased from 0.9rem to 1rem */
  color: #666;
  font-weight: 500; /* Added font weight */
}

/* Customize scrollbar for better appearance */
.table-wrapper::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

.table-wrapper::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 4px;
}

.table-wrapper::-webkit-scrollbar-thumb {
  background: #169d53;
  border-radius: 4px;
}

.table-wrapper::-webkit-scrollbar-thumb:hover {
  background: #0f6c44;
}

.form-columns {
  display: flex;
  gap: 15px;
}

.form-column {
  flex: 1;
  padding: 10px;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  text-align: left;
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 5px;
  display: block;
}

input, select {
  width: 100%;
  max-width: 500px;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.form-column {
flex: 1;
padding: 1.2rem;
padding-top: 2.5rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr); /* 4 columns */
  grid-gap: 20px; /* Spacing between items */
  margin-top: 20px;
}

.form-group {
  margin-bottom: 10px;
}

.label {
font-weight: bold;
margin-bottom: 5px;
display: block;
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
}

.button-group {
display: flex;
justify-content: flex-end;
margin-top: 10px;
gap: 10px;
}

.cancel-button,
.submit-button {
padding: 10px 20px;
border: none;
border-radius: 5px;
cursor: pointer;
transition: background-color 0.3s;
}

.cancel-button {
background-color: #ccc;
color: white;
font-weight: bold;
}

.submit-button {
background-color: #188754;
color: white;
}

.submit-button:hover {
background-color: #0f6c44;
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

.add-button-small {
  display: flex;
  align-items: center;
  gap: 0.5rem;
background-color: #169d53;
color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 6px;
  font-weight: 500;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 0.5rem;
}

.add-button-small:hover {
  background-color: #0f6c44;
  transform: translateY(-1px);
}

.add-button-small i {
  font-size: 0.9rem;
  color: white;
  opacity: 1;
}

.error-message {
  color: red;
  font-size: 0.875rem;
  margin-top: 5px;
  display: block;
}

.error-message-contact {
  color: red;
  font-size: .8rem;
  margin-top: 5px;
  display: block;
  position: absolute;
  margin-left:2.5rem;
}

.required {
  color: red;
  margin-left: 1px;
  position:absolute;
}
</style>