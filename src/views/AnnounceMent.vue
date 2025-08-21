<template>
  <main>
    <div class="top-container">
      <div class="title-section">
        <i class="fas fa-bullhorn"></i>
        <h1>Announcements</h1>
      </div>
      <button 
        v-if="!activeAnnouncementExists"
        @click="showForm = true" 
        class="add-post-button">
        <i class="fas fa-plus"></i>
        Add Post
      </button>
      <button 
        v-else 
        @click="openEditForm" 
        class="add-post-button">
        <i class="fas fa-edit"></i>
        Edit Post
      </button>
    </div>

    <div class="content-container">
      <div class="announcements-display">
        <div v-if="announcements.length === 0 || !activeAnnouncementExists" class="announcement">
          <h3>No announcements yet</h3>
          <p>Create a new announcement by clicking the "Add Post" button.</p>
        </div>
        <div v-for="announcement in announcements.filter(a => a.is_active === 0)" 
             :key="announcement.id" 
             class="announcement">
          <h3>{{ announcement.message }}</h3>
          <p>Expires on: {{ formatDate(announcement.ann_exp) }}</p>
        </div>
      </div>
    </div>

    <!-- Modal -->
    <div class="modal" v-if="showForm">
      <div class="modal-content">
        <div class="modal-header">
          <h2>{{ isEditing ? 'Edit Announcement' : 'Post an Announcement' }}</h2>
          <button class="close-button" @click="closeForm">&times;</button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="isEditing ? updateAnnouncement() : postAnnouncement()">
            <div class="form-group">
              <label for="message">Content</label>
              <textarea 
                id="message" 
                v-model="formAnnouncement.message" 
                placeholder="Enter your announcement message here..."
                required
              ></textarea>
            </div>
            <div class="form-group">
              <label for="ann_exp">Expiry Date</label>
              <input 
                type="date" 
                id="ann_exp" 
                v-model="formAnnouncement.ann_exp"
                :min="minDate" 
                required 
              />
            </div>
            <div class="form-buttons">
              <button type="button" @click="closeForm" class="cancel-button">Cancel</button>
              <button type="submit" class="save-button">
                {{ isEditing ? 'Update' : 'Post' }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </main>
</template>

<script>
import axios from 'axios';
import Swal from 'sweetalert2';

export default {
  name: 'AnnouncementView',
  data() {
    return {
      showForm: false,
      newAnnouncement: {
        message: '',
        ann_exp: ''
      },
      isEditing: false,
      formAnnouncement: {
        id: null,
        message: '',
        ann_exp: ''
      },
      announcements: [],
    };
  },
  computed: {
    activeAnnouncementExists() {
    return this.announcements.some((announcement) => announcement.is_active === 0);
  },
    minDate() {
      return new Date().toISOString().split('T')[0];
    }
  },
  methods: {
    formatDate(date) {
      const options = { year: 'numeric', month: 'long', day: 'numeric' };
      return new Date(date).toLocaleDateString(undefined, options);
    },
    fetchAnnouncements() {
      axios.get('http://127.0.0.1:8000/api/announcement')
        .then((response) => {
          console.log('Fetched Announcements:', response.data);
          this.announcements = response.data;
        })
        .catch((error) => {
          console.error('Error fetching announcements:', error);
        });
    },
    postAnnouncement() {
      const today = new Date().toISOString().split('T')[0];

      if (this.formAnnouncement.ann_exp <= today) {
        Swal.fire('Error', 'The expiry date cannot be today or in the past.', 'error');
        return;
      }

      Swal.fire({
        title: 'Confirm Post',
        text: 'Are you sure you want to post this announcement?',
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Yes, Post it!',
        cancelButtonText: 'Cancel'
      }).then((result) => {
        if (result.isConfirmed) {
          axios.post('http://127.0.0.1:8000/api/announcement', this.formAnnouncement)
            .then(() => {
              Swal.fire('Success', 'Announcement posted successfully!', 'success')
                .then(() => window.location.reload());
            })
            .catch(error => {
              Swal.fire('Error', 'Failed to post announcement.', 'error');
              console.error('Error posting announcement:', error);
            });
        }
      });
    },
    openEditForm() {
      const activeAnnouncement = this.announcements.find((announcement) => announcement.is_active === 0);
      if (activeAnnouncement) {
        console.log('Editing announcement:', activeAnnouncement);
        this.formAnnouncement = { ...activeAnnouncement };
        this.isEditing = true;
        this.showForm = true;
      }
    },
    updateAnnouncement() {
      Swal.fire({
        title: 'Confirm Update',
        text: 'Are you sure you want to update this announcement?',
        icon: 'warning',
        showCancelButton: true,
        confirmButtonText: 'Yes, Update it!',
        cancelButtonText: 'Cancel'
      }).then((result) => {
        if (result.isConfirmed) {
          axios.put(`http://127.0.0.1:8000/api/announcement/${this.formAnnouncement.ann_id}`, {
            message: this.formAnnouncement.message,
            ann_exp: this.formAnnouncement.ann_exp
          })
          .then(() => {
            Swal.fire('Updated!', 'The announcement has been updated.', 'success');
            this.showForm = false;
            this.isEditing = false;
            this.fetchAnnouncements();
          })
          .catch(error => {
            Swal.fire('Error', 'Failed to update announcement.', 'error');
            console.error('Error updating announcement:', error);
          });
        }
      });
    },
    closeForm() {
      this.showForm = false;
      this.isEditing = false;
      this.formAnnouncement = { id: null, message: '', ann_exp: '' };
    },
  },
  mounted() {
    this.fetchAnnouncements();
  }
};
</script>

<style scoped>
/* General container styles */
.main {
  font-family: 'Roboto', sans-serif;
  background-color: #f9fafb;
  padding: 20px;
}

/* Top container and title styling */
.top-container {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
  padding: 1.5rem;
  border-radius: 12px;
  margin: 2rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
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
  letter-spacing: 0.5px;
}

.add-post-button {
  background: white;
  color: #169d53;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.add-post-button:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.15);
  background: #f8f9fa;
}

.content-container {
  margin: 0 2rem;
  background: white;
  border-radius: 12px;
  border: 1px solid #169d53;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 1.5rem;
}

/* Modal styling */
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

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #333;
  font-size: 0.95rem;
}

.form-group textarea {
  width: 90%;
  min-height: 200px;
  resize: vertical;
  padding: 0.75rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  background-color: #f8f9fa;
}

.form-group textarea:focus {
  outline: none;
  border-color: #169d53;
  box-shadow: 0 0 0 3px rgba(22, 157, 83, 0.1);
}

.form-group input[type="date"] {
  width: 90%;
  padding: 0.75rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  background-color: #f8f9fa;
}

.form-group input[type="date"]:focus {
  outline: none;
  border-color: #169d53;
  box-shadow: 0 0 0 3px rgba(22, 157, 83, 0.1);
}

.form-buttons {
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

.save-button,
.cancel-button {
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  min-width: 120px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.save-button {
  background: linear-gradient(135deg, #169d53 0%, #0f6c44 100%);
  color: white;
  border: none;
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.15);
}

.save-button:hover {
  background: linear-gradient(135deg, #0f6c44 0%, #0a4e31 100%);
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(22, 157, 83, 0.2);
}

.cancel-button {
  background: linear-gradient(135deg, #dc3545 0%, #c82333 100%);
  color: white;
  border: none;
  box-shadow: 0 2px 4px rgba(220, 53, 69, 0.15);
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

.announcements-display {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.announcement {
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  transition: all 0.3s ease;
}

.announcement:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.announcement h3 {
  color: #333;
  font-size: 1.1rem;
  font-weight: 600;
  margin: 0 0 1rem 0;
}

.announcement p {
  color: #666;
  font-size: 0.95rem;
  margin: 0;
}

.close-button {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: none;
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
  opacity: 0.8;
  transition: opacity 0.3s ease;
}

.close-button:hover {
  opacity: 1;
}
</style>
