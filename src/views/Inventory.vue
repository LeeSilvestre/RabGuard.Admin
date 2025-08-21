<template>
  <div class="top-container">
    <div class="header-content">
      <div class="title-section">
        <i class="fas fa-vials"></i>
        <h1>Inventory Management</h1>
    </div>
    </div>
  </div>
  
  <div class="legend-container">
    <div class="legend-card">
      <h3>Stocks Legend</h3>
      <div class="legend-content">
        <div class="legend-item">
          <span class="legend-color high"></span>
          <span class="legend-text">High/Average Stock</span>
        </div>
        <div class="legend-item">
          <span class="legend-color middle"></span>
          <span class="legend-text">Running Low Stock</span>
        </div>
        <div class="legend-item">
          <span class="legend-color low"></span>
          <span class="legend-text">Low Stock</span>
        </div>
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
            placeholder="Search by Generic Name, Brand Name, or Status" 
            class="search-bar"
          >
        </div>
      </div>
      <div class="action-section">
        <button class="add-button" @click="openAddModal">
          <i class="fas fa-plus"></i>
          Add New Item
        </button>
      </div>
    </div>

    <!-- Vaccines Table -->
    <div class="table-container-vaccine">
      <div class="table-header">
        <h2 class="table-title">Vaccines</h2>
      </div>
      <div class="table-wrapper">
        <table v-if="paginatedVaccines.length > 0">
          <thead>
            <tr>
              <th>GENERIC NAME</th>
              <th>BRAND NAME</th>
              <th>ON-HAND STOCKS</th>
              <th>HALF</th>
              <th>STATUS</th>
              <th>USED</th>
              <th>TOTAL</th>
              <th>RE-STOCK AT</th>
              <th>ACTION</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in paginatedVaccines" :key="item.vaccine_id">
              <td>{{ item.generic_name }}</td>
              <td>{{ item.brand_name }}</td>
              <td :style="{ color: getStockColor(item.hand_stocks, item.warning) }">
                <div class="stock-status">
                  <span class="stock-number">{{ Math.floor(item.hand_stocks) }}</span>
                  <span v-if="item.hand_stocks <= item.warning" class="stock-alert" :title="'Re-stock threshold: ' + item.warning">
                    <i class="fas fa-exclamation-circle"></i>
                  </span>
                </div>
              </td>
              <td>
                <span v-if="item.halfed == 1" class="badge green" title="This item is available">
                  <i class="fas fa-check-circle"></i>
                  AVAILABLE
                </span>
                <span v-else class="badge gray" title="This item is not available">
                  <i class="fas fa-xmark-circle"></i>
                  NOT AVAILABLE
                </span>
              </td>
              <td>
                <span v-if="item.is_expired == 1" class="badge yellow-orange" title="This item will expire within 30 days">
                  <i class="fas fa-exclamation-triangle"></i>
                  EXPIRING SOON
                </span>
                <span v-else-if="item.is_expired == 2" class="badge red" title="This item has expired">
                  <i class="fas fa-times-circle"></i>
                  EXPIRED
                </span>
                <span v-else class="badge green" title="This item is not near expiry">
                  <i class="fas fa-check-circle"></i>
                  GOOD
                </span>
              </td>
              <td>{{ Math.floor(item.used_today) }}</td>
              <td :style="{ color: getStockColor(calculateTotal(item), item.warning) }">
                {{ Math.floor(calculateTotal(item)) || 0 }}
              </td>
              <td>
                <span class="restock-value" :class="{ 'warning': item.hand_stocks <= item.warning }">
                  {{ Math.floor(item.warning) }}
                </span>
              </td>
              <td>
                <button @click="openEditModal(item)" class="edit-button">Use</button>
                <button @click="openProcurementModal(item)" class="edit-button">Re-Stock</button>
              </td>
            </tr>
          </tbody>
        </table>
        <div v-else class="no-results">
          <div class="no-results-content">
            <i class="fas fa-search"></i>
            <h3>No Vaccines Found</h3>
            <p>{{ searchQuery ? 'Try adjusting your search or filters' : 'No vaccines have been added yet' }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Supplies Table -->
    <div class="table-container-supplies">
      <div class="table-header">
        <h2 class="table-title">Supplies</h2>
      </div>
      <div class="table-wrapper">
        <table v-if="paginatedSupplies.length > 0">
          <thead>
            <tr>
              <th>GENERIC NAME</th>
              <th>BRAND NAME</th>
              <th>ON-HAND STOCKS</th>
              <!-- <th>STATUS</th> -->
              <th>USED</th>
              <th>TOTAL</th>
              <th>RE-STOCK AT</th>
              <th>ACTION</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in paginatedSupplies" :key="item.vaccine_id">
              <td>{{ item.generic_name }}</td>
              <td>{{ item.brand_name }}</td>
              <td :style="{ color: getStockColor(item.hand_stocks, item.warning) }">
                <div class="stock-status">
                  <span class="stock-number">{{ Math.floor(item.hand_stocks) }}</span>
                  <span v-if="item.hand_stocks <= item.warning" class="stock-alert" :title="'Re-stock threshold: ' + item.warning">
                    <i class="fas fa-exclamation-circle"></i>
                  </span>
                </div>
              </td>
              <!-- <td>
                <span v-if="item.is_expired === 1" class="badge yellow-orange" title="This item will expire within 30 days">
                  <i class="fas fa-exclamation-triangle"></i>
                  EXPIRING SOON
                </span>
                <span v-else-if="item.is_expired === 2" class="badge red" title="This item has expired">
                  <i class="fas fa-times-circle"></i>
                  EXPIRED
                </span>
                <span v-else class="badge green" title="This item is not near expiry">
                  <i class="fas fa-check-circle"></i>
                  GOOD
                </span>
              </td> -->
              <td>{{ Math.floor(item.used_today) }}</td>
              <td :style="{ color: getStockColor(calculateTotal(item), item.warning) }">
                {{ Math.floor(calculateTotal(item)) || 0 }}
              </td>
              <td>
                <span class="restock-value" :class="{ 'warning': item.hand_stocks <= item.warning }">
                  {{ Math.floor(item.warning) }}
                </span>
              </td>
              <td>
                <button @click="openEditModal(item)" class="edit-button">Use</button>
                <button @click="openProcurementModal(item)" class="edit-button">Re-Stock</button>
              </td>
            </tr>
          </tbody>
        </table>
        <div v-else class="no-results">
          <div class="no-results-content">
            <i class="fas fa-search"></i>
            <h3>No Supplies Found</h3>
            <p>{{ searchQuery ? 'Try adjusting your search or filters' : 'No supplies have been added yet' }}</p>
          </div>
        </div>
      </div>
      <!-- Pagination for Supplies -->
      <div class="pagination">
        <button 
          :disabled="suppliesCurrentPage === 1" 
          @click="suppliesCurrentPage--" 
          class="pagination-button"
        >
          <i class="fas fa-chevron-left"></i>
        </button>
        <span class="page-info">Page {{ suppliesCurrentPage }} of {{ totalSuppliesPages || 1 }}</span>
        <button 
          :disabled="suppliesCurrentPage >= totalSuppliesPages" 
          @click="suppliesCurrentPage++" 
          class="pagination-button"
        >
          <i class="fas fa-chevron-right"></i>
        </button>
      </div>
    </div>
  </div>

  <!-- Add Vaccine Modal -->
  <div class="modal" v-if="showAddModal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>Add New Vaccine</h2>
      </div>
      <div class="modal-body">
      <div class="form-grid">
        <div class="form-group">
            <label>Generic Name <span class="required">*</span></label>
            <input 
              type="text" 
              v-model="newVaccine.generic_name" 
              placeholder="Enter generic name"
              required
            >
        </div>

        <div class="form-group">
            <label>Brand Name <span class="required">*</span></label>
            <input 
              type="text" 
              v-model="newVaccine.brand_name" 
              placeholder="Enter brand name"
              required
            >
        </div>

        <div class="form-group">
            <label>On-Hand Stocks <span class="required">*</span></label>
            <input 
              type="number" 
              v-model="newVaccine.hand_stocks" 
              placeholder="Enter initial stock quantity"
              min="1" 
              required
            >
        </div>

        <div class="form-group">
            <label>Re-Stock At <span class="required">*</span></label>
            <input 
              type="number" 
              v-model="newVaccine.warning" 
              placeholder="Enter re-stock threshold"
              min="1" 
              required
            >
        </div>
        </div>
      </div>
      <div class="modal-footer">
        <button class="cancel-button" @click="closeAddModal">Cancel</button>
        <button class="submit-button" @click="submitNewVaccine">Submit</button>
      </div>
    </div>
  </div>

  <!-- Edit Modal (Vaccine Usage) -->
  <div class="modal" v-if="showEditModal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>Vaccine Usage</h2>
      </div>
      <div class="modal-body">
      <div class="form-grid">
        <div class="form-group">
            <label>Generic Name</label>
          <input type="text" v-model="selectedItem.generic_name" disabled>
        </div>

        <div class="form-group">
            <label>Brand Name</label>
          <input type="text" v-model="selectedItem.brand_name" disabled>
        </div>

        <div class="form-group">
            <label>Available On-Hand Stocks</label>
          <input type="text" v-model="selectedItem.hand_stocks" disabled>
        </div>

        <div class="form-group">
            <label>On-Hand Stocks to Use <span class="required">*</span></label>
            <input type="number" v-model="amountToUse" min="0" required placeholder="Enter amount to use">
        </div>
        </div>
      </div>
      <div class="modal-footer">
        <button class="cancel-button" @click="closeEditModal">Cancel</button>
        <button class="submit-button" @click="submitUsage">Submit</button>
      </div>
    </div>
  </div>

  <!-- Procurement Modal (Re-Stock) -->
  <div class="modal" v-if="showProcurementModal">
    <div class="modal-content">
      <div class="modal-header">
        <h2>Vaccine Re-Stock</h2>
      </div>
      <div class="modal-body">
      <div class="form-grid">
        <div class="form-group">
            <label>Generic Name</label>
          <input type="text" v-model="selectedItem.generic_name" disabled>
        </div>

        <div class="form-group">
            <label>Brand Name</label>
          <input type="text" v-model="selectedItem.brand_name" disabled>
        </div>

        <div class="form-group">
            <label>Current On-Hand Stocks</label>
          <input type="text" v-model="selectedItem.hand_stocks" disabled>
        </div>

        <div class="form-group">
            <label>New On-Hand Stocks <span class="required">*</span></label>
            <input type="number" v-model="newHandStocks" min="1" required placeholder="Enter new stock quantity">
        </div>
        </div>
      </div>
      <div class="modal-footer">
        <button class="cancel-button" @click="closeProcurementModal">Cancel</button>
        <button class="submit-button" @click="submitProcurement">Submit</button>
      </div>
    </div>
  </div>

  <!-- Daily Usage Table -->
  <!-- <div class="patients-list-container">
    <h2>DAILY USAGE</h2>
    <div class="date-filter">
      <input 
        type="date" 
        v-model="selectedDate"
        :max="minDate"
        class="border p-2 rounded"
        @change="filterRecords"
      />
      <button @click="clearDate" class="all-button">All</button>
    </div>
    <br>
    <table class="patients-table">
      <thead>
        <tr>
          <th>NO.</th>
          <th>DATE</th>
          <th>ON-HAND STOCKS USED</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(usage, index) in filteredDailyUsage" :key="usage.id">
          <td>{{ index + 1 }}</td>
          <td>{{ formatDate(usage.date_used) }}</td>
          <td>{{ usage.stocks_used }}</td>
        </tr>
      </tbody>
    </table>
  </div> -->
</template>

<script>
import axios from 'axios';
import Swal from 'sweetalert2';

export default {
  name: 'InventoryList',
  data() {
    return {
      selectedDate: "",
      currentPage: 1,
      itemsPerPage: 10,
      suppliesPerPage: 5,
      suppliesCurrentPage: 1,
      inventory: [],
      dailyUsage: [],
      allDailyUsage: [],
      showEditModal: false,
      selectedItem: {},
      amountToUse: 0,
      showProcurementModal: false,
      newHandStocks: 0,
      showAddModal: false,
      newVaccine: {
        generic_name: '',
        brand_name: '',
        hand_stocks: '',
        warning: ''
      },
      searchQuery: '',
    };
  },
  mounted() {
    this.fetchInventory();
    this.fetchDailyUsage();
    this.selectedDate = "";
  },
  computed: {
    minDate() {
      const today = new Date();
      return today.toISOString().split("T")[0];
    },
    filteredDailyUsage() {
      if (!this.selectedDate) {
        return this.allDailyUsage; // Show all records
      }
      return this.allDailyUsage.filter(usage => usage.date_used == this.selectedDate);
    },
    filteredInventory() {
      if (!this.searchQuery) return this.inventory;
      
      const query = this.searchQuery.toLowerCase();
      return this.inventory.filter(item => 
        item.generic_name.toLowerCase().includes(query) ||
        item.brand_name.toLowerCase().includes(query) ||
        (item.is_expired === 1 && 'expiring'.includes(query)) ||
        (item.is_expired === 2 && 'expired'.includes(query)) ||
        (item.halfed === 1 && 'available'.includes(query))
      );
    },
    paginatedInventory() {
      const start = (this.currentPage - 1) * this.itemsPerPage;
      const end = start + this.itemsPerPage;
      return this.filteredInventory.slice(start, end);
    },
    totalPages() {
      return Math.ceil(this.filteredInventory.length / this.itemsPerPage);
    },
    lowStockCount() {
      return this.inventory.filter(item => item.hand_stocks <= item.warning).length;
    },
    vaccines() {
      return this.filteredInventory.filter(item => item.vaccine_id === 1);
    },
    supplies() {
      return this.filteredInventory.filter(item => item.vaccine_id !== 1);
    },
    paginatedVaccines() {
      return this.vaccines;
    },
    paginatedSupplies() {
      const start = (this.suppliesCurrentPage - 1) * this.suppliesPerPage;
      const end = start + this.suppliesPerPage;
      return this.supplies.slice(start, end);
    },
    totalSuppliesPages() {
      return Math.max(1, Math.ceil(this.supplies.length / this.suppliesPerPage));
    }
  },
  watch: {
    searchQuery() {
      this.currentPage = 1;
      this.suppliesCurrentPage = 1;
    },
    supplies: {
      handler(newSupplies) {
        const maxPage = Math.max(1, Math.ceil(newSupplies.length / this.suppliesPerPage));
        if (this.suppliesCurrentPage > maxPage) {
          this.suppliesCurrentPage = 1;
        }
      },
      immediate: true
    }
  },
  methods: {
    getStockColor(stock, warning) {
      if (stock <= warning) {
        return "red"; // Critical stock level
      } else if (stock <= warning + 10) {
        return "#FFB600"; // Warning level (yellow)
      } else {
        return "green"; // Safe stock level
      }
    },
    getStockStatus(stock, warning) {
      if (stock <= warning) {
        return {
          class: 'critical',
          icon: 'fas fa-exclamation-circle',
          message: 'Re-stock Required'
        };
      } else if (stock <= warning + 10) {
        return {
          class: 'warning',
          icon: 'fas fa-exclamation-triangle',
          message: 'Running Low'
        };
      } else {
        return {
          class: 'good',
          icon: 'fas fa-check-circle',
          message: 'Stock Good'
        };
      }
    },
    openAddModal() {
      this.showAddModal = true;
    },
    closeAddModal() {
      this.showAddModal = false;
      this.newVaccine = { generic_name: '', brand_name: '', hand_stocks: '', warning: '' };
    },
    async submitNewVaccine() {
      try {
        // Validate all required fields
        if (!this.newVaccine.generic_name || !this.newVaccine.brand_name) {
          Swal.fire('Error', 'Generic name and brand name are required.', 'error');
        return;
      }

        if (!this.newVaccine.hand_stocks || this.newVaccine.hand_stocks <= 0) {
          Swal.fire('Error', 'Initial stock quantity must be greater than 0.', 'error');
          return;
        }

        if (!this.newVaccine.warning || this.newVaccine.warning <= 0) {
          Swal.fire('Error', 'Re-stock threshold must be greater than 0.', 'error');
          return;
        }

        // Prepare the data - only include fields that exist in the database
        const vaccineData = {
          generic_name: this.newVaccine.generic_name.trim(),
          brand_name: this.newVaccine.brand_name.trim(),
          hand_stocks: parseFloat(this.newVaccine.hand_stocks),
          warning: parseFloat(this.newVaccine.warning),
          used_today: 0,
          halfed: 0
        };

        console.log('Sending vaccine data:', vaccineData); // Debug log

        // Send request to server
        const response = await axios.post('http://127.0.0.1:8000/api/inventory', vaccineData);
        console.log('Server response:', response.data); // Debug log

        if (response.data) {
          await Swal.fire({
            title: 'Success!',
            text: 'Vaccine added successfully',
            icon: 'success',
            confirmButtonColor: '#169d53'
          });
        this.fetchInventory();
        this.closeAddModal();
        }
      } catch (error) {
        console.error('Error adding vaccine:', error);
        let errorMessage = 'Failed to add vaccine.';
        
        // Check if there's a more specific error message from the server
        if (error.response) {
          if (error.response.data && error.response.data.message) {
            errorMessage = error.response.data.message;
          } else if (error.response.data && typeof error.response.data === 'string') {
            errorMessage = error.response.data;
          }
          console.log('Server error details:', error.response.data);
        }

        Swal.fire({
          title: 'Error',
          text: errorMessage,
          icon: 'error',
          confirmButtonColor: '#dc3545'
        });
      }
    },
    async submitProcurement() {
      if (this.newHandStocks <= 0) {
        Swal.fire('Error', 'Please enter a valid amount for procurement.', 'error');
        return;
      }

      try {
        // Parse the current hand_stocks to a float and add the newHandStocks to it.
        const currentHandStocks = parseFloat(this.selectedItem.hand_stocks); // Convert current hand_stocks to float
        const updatedHandStocks = currentHandStocks + parseFloat(this.newHandStocks); // Add new hand_stocks to current stocks

        // Make sure the new hand_stocks value is valid (not less than current)
        if (updatedHandStocks <= currentHandStocks) {
          Swal.fire('Error', 'New hand stocks must be greater than current hand stocks.', 'error');
          return;
        }

        // Send the PUT request to update the inventory on the backend
        await axios.put(`http://127.0.0.1:8000/api/inventory/${this.selectedItem.vaccine_id}`, {
          hand_stocks: updatedHandStocks,
        });

        // Display success message
        Swal.fire('Success', 'Re-stock successfully updated!', 'success');
        
        // Fetch the updated inventory and close the modal
        this.fetchInventory();
        this.closeProcurementModal();
      } catch (error) {
        console.error('Error updating procurement:', error);
        Swal.fire('Error', 'Failed to update procurement.', 'error');
      }
    },
    openProcurementModal(item) {
      this.selectedItem = { ...item }; // Copy item details
      this.newHandStocks = 0;
      this.showProcurementModal = true;
    },
    closeProcurementModal() {
      this.showProcurementModal = false;
    },
    openEditModal(item) {
      this.selectedItem = { ...item }; // Copy item details
      this.amountToUse = 0;
      this.showEditModal = true;
    },
    closeEditModal() {
      this.showEditModal = false;
    },
    async submitUsage() {
      if (this.amountToUse <= 0) {
        Swal.fire('Error', 'Please enter a valid amount to use.', 'error');
        return;
      }
      if (this.amountToUse > this.selectedItem.hand_stocks) {
        Swal.fire('Error', 'Not enough hand stocks available.', 'error');
        return;
      }
      try {
        const response = await axios.post(`http://127.0.0.1:8000/api/inventory/decrease/${this.selectedItem.vaccine_id}`, {
          amount: this.amountToUse
        });
        Swal.fire('Success', response.data.message, 'success');
        this.fetchInventory();
        this.closeEditModal();
      } catch (error) {
        Swal.fire('Error', 'Failed to update inventory.', 'error');
      }
    },
    clearDate() {
      this.selectedDate = "";
      this.dailyUsage = this.allDailyUsage; // Reset to show all
    },
    formatDate(dateString) {
      const date = new Date(dateString);
      const options = { month: 'long', day: 'numeric', year: 'numeric' };
      return date.toLocaleDateString('en-US', options);
    },
    async fetchInventory() {
      try {
        const response = await axios.get('http://127.0.0.1:8000/api/inventory');
        // Process the inventory data
        this.inventory = response.data.map(item => {
          const today = new Date();
          const expiryDate = item.expiry_date ? new Date(item.expiry_date) : null;
          
          let is_expired;
          if (!expiryDate) {
            is_expired = 0; // No expiry date
          } else {
            const daysUntilExpiry = Math.ceil((expiryDate - today) / (1000 * 60 * 60 * 24));
            if (daysUntilExpiry <= 0) {
              is_expired = 2; // Expired
            } else if (daysUntilExpiry <= 30) {
              is_expired = 1; // Expiring soon (within 30 days)
            } else {
              is_expired = 0; // Not expired
            }
          }

          // Ensure numeric values
          const handStocks = parseFloat(item.hand_stocks) || 0;
          const usedToday = parseFloat(item.used_today) || 0;
          const warning = parseFloat(item.warning) || 0;
          
          return {
            ...item,
            is_expired,
            hand_stocks: handStocks,
            used_today: usedToday,
            warning: warning
          };
        });

        // Check for low stock items
        const lowStockItems = this.inventory.filter(item => item.hand_stocks <= item.warning);
        if (lowStockItems.length > 0) {
          this.showSequentialLowStockAlerts(lowStockItems);
        }
        
        console.log('Processed inventory data:', this.inventory);
      } catch (error) {
        console.error('Error fetching inventory:', error);
      }
    },
    async fetchDailyUsage() {
      try {
        const response = await axios.get('http://127.0.0.1:8000/api/usage');
        this.allDailyUsage = response.data;
        this.dailyUsage = response.data; // Default display
      } catch (error) {
        console.error('Error fetching daily usage:', error);
      }
    },
    filterRecords() {
      this.dailyUsage = this.filteredDailyUsage;
    },
    async showSequentialLowStockAlerts(lowStockItems) {
      const totalItems = lowStockItems.length;
      
      for (let i = 0; i < lowStockItems.length; i++) {
        const item = lowStockItems[i];
        const isLastItem = i === lowStockItems.length - 1;

        const result = await Swal.fire({
          title: `Low Stock Alert! (${i + 1}/${totalItems})`,
          html: `
            <div class="alert-content">
              <div class="progress-bar">
                <div class="progress" style="width: ${((i + 1) / totalItems) * 100}%"></div>
              </div>
              <div class="stock-item">
                <p class="item-name"><strong>${item.generic_name}</strong></p>
                <div class="stock-details">
                  <p>Current Stock: <span class="critical">${Math.floor(item.hand_stocks)}</span></p>
                  <p>Re-stock Level: <span class="warning">${Math.floor(item.warning)}</span></p>
                </div>
              </div>
              <p class="alert-message">This item needs to be restocked soon.</p>
            </div>
          `,
          icon: 'warning',
          showDenyButton: true, // Always show Re-stock Now
          showCancelButton: !isLastItem, // Only show Skip All on non-last items
          confirmButtonText: isLastItem ? 'Close' : 'Next',
          denyButtonText: 'Re-stock Now',
          cancelButtonText: 'Skip All',
          confirmButtonColor: isLastItem ? '#169d53' : '#6c757d', // Green for Close, Gray for Next
          denyButtonColor: '#169d53',
          cancelButtonColor: '#dc3545',
          allowOutsideClick: false
        });

        if (result.isDenied) {
          // User clicked "Re-stock Now"
          this.openProcurementModal(item);
          break;
        } else if (!isLastItem && result.dismiss === Swal.DismissReason.cancel) {
          // User clicked "Skip All" (only available on non-last items)
          break;
        } else if (isLastItem && result.isConfirmed) {
          // User clicked "Close" on last item
          break;
        }
        // If user clicked "Next", continue to next item
      }
    },
    calculateTotal(item) {
      const handStocks = parseFloat(item.hand_stocks) || 0;
      const usedToday = parseFloat(item.used_today) || 0;
      return handStocks + usedToday;
    }
  }
};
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
  padding: 1.5rem;

  border-radius: 8px;

  margin-top:-0.3rem;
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
  width: 100%;
  height: 42px;
  padding: 0 1rem 0 2.5rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  background-color: #f8f9fa;
  line-height: 42px;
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

.action-section {
  display: flex;
  align-items: center;
  height: 42px;
}

.add-button {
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
  white-space: nowrap;
}

.add-button:hover {
  background-color: #0f6c44;
  transform: translateY(-1px);
  box-shadow: 0 4px 6px rgba(22, 157, 83, 0.3);
}

.table-container-vaccine {
  border: 1px solid #169d53;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  background: white;
  display: flex;
  flex-direction: column;
  height: auto;
  margin: 0;
}

.table-container-supplies {
  border: 1px solid #169d53;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  background: white;
  display: flex;
  flex-direction: column;
  height: auto;
  margin: 0;
}

.table-wrapper {
  flex: 1;
  overflow: auto;
  position: relative;
  margin: 0;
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

/* Customize scrollbar */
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

/* Action Buttons */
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

.edit-button:active {
  transform: translateY(0);
}

/* Badge Styles */
.badge {
  padding: 6px 12px;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.85rem;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-width: 100px;
  justify-content: center;
  transition: all 0.3s ease;
}

.badge i {
  font-size: 0.9rem;
}

.green {
  background-color: #28a745;
  color: white;
  box-shadow: 0 2px 4px rgba(40, 167, 69, 0.2);
}

.yellow-orange {
  background-color: #ffae42;
  color: black;
  box-shadow: 0 2px 4px rgba(255, 174, 66, 0.2);
}

.red {
  background-color: #dc3545;
  color: white;
  box-shadow: 0 2px 4px rgba(220, 53, 69, 0.2);
}

.gray {
  background-color: #6c757d;
  color: white;
  box-shadow: 0 2px 4px rgba(108, 117, 125, 0.2);
}

.gray:hover {
  box-shadow: 0 4px 6px rgba(108, 117, 125, 0.3);
}

.badge:hover {
  transform: translateY(-1px);
  cursor: help;
}

.green:hover {
  box-shadow: 0 4px 6px rgba(40, 167, 69, 0.3);
}

.yellow-orange:hover {
  box-shadow: 0 4px 6px rgba(255, 174, 66, 0.3);
}

.red:hover {
  box-shadow: 0 4px 6px rgba(220, 53, 69, 0.3);
}

/* Table Container */
.table-container {
  border: 1px solid #169d53;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  background: white;
  display: flex;
  flex-direction: column;
  height: 100px;
  margin: 0;
}

.table-container {
  border: 1px solid #169d53;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  background: white;
  display: flex;
  flex-direction: column;
  height: 100px;
  margin: 0;
}

.table-wrapper {
  flex: 1;
  overflow: auto;
  position: relative;
  margin: 0;
}

/* Action Column */
td:last-child {
  white-space: nowrap;
  min-width: 180px;
}

/* Status and Stock Colors */
td[style*="color: red"] {
  font-weight: 600;
}

td[style*="color: green"] {
  font-weight: 600;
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
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.pagination-button:hover:not(:disabled) {
  background-color: #169d53;
  color: white;
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(22, 157, 83, 0.2);
}

.pagination-button:disabled {
  background-color: #f1f1f1;
  border-color: #ccc;
  color: #999;
  cursor: not-allowed;
}

.page-info {
  font-size: 0.95rem;
  color: #666;
  font-weight: 500;
  background-color: white;
  padding: 10px 16px;
  border-radius: 8px;
  border: 1px solid #e0e0e0;
}

/* Legend Styles */
.legend-container {
  padding: 0 2rem;
  margin: 0 2rem;
  margin-bottom: 1rem;
}

.legend-card {
  background: white;
  padding: 1rem 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  display: inline-block;
  float: right;
}

.legend-card h3 {
  margin: 0 0 0.75rem 0;
  font-size: 0.95rem;
  font-weight: 600;
  color: #333;
}

.legend-content {
display: flex;
  gap: 1.5rem;
}

.legend-item {
  display: flex;
align-items: center;
  gap: 0.5rem;
}

.legend-color {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  display: inline-block;
}

.legend-text {
  font-size: 0.9rem;
  color: #666;
  font-weight: 500;
}

.high { background: #28a745; }
.middle { background: #ffae42; }
.low { background: #dc3545; }

/* Modal Styles */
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
width: 90%;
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

.form-group input:disabled {
  background-color: #f8f9fa;
  color: #666;
  cursor: not-allowed;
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

/* Restock Value Styles */
.restock-value {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 4px;
  font-weight: 600;
  transition: all 0.3s ease;
  background-color: #f8f9fa;
  border: 1px solid #e0e0e0;
}

.restock-value.warning {
  color: #dc3545;
  background-color: #fff5f5;
  border-color: #dc3545;
}

/* Stock Status Styles */
.stock-status {
display: flex;
  justify-content: center;
  align-items: center;
  gap: 0.5rem;
}

.stock-number {
  font-weight: 600;
}

.stock-alert {
  color: #dc3545;
  animation: pulse 2s infinite;
  cursor: help;
}

.alert-content {
  text-align: left;
  padding: 1rem;
}

.stock-details {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 1rem;
  margin: 1rem 0;
  max-height: 300px;
  overflow-y: auto;
}

.stock-item {
  padding: 0.75rem 0;
}

.stock-item:not(:last-child) {
  border-bottom: 1px solid #e0e0e0;
}

.stock-item p {
  margin: 0.25rem 0;
display: flex;
  justify-content: space-between;
  gap: 1rem;
}

.stock-item strong {
  color: #333;
}

.critical {
  color: #dc3545;
  font-weight: 600;
}

.warning {
  color: #ffc107;
  font-weight: 600;
}

hr {
  margin: 0.5rem 0;
  border: 0;
  border-top: 1px solid #e0e0e0;
}

@keyframes pulse {
  0% {
    transform: scale(1);
    opacity: 1;
  }
  50% {
    transform: scale(1.2);
    opacity: 0.8;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

/* Stock Alert Styles */
.alert-content {
  text-align: left;
  padding: 1rem;
}

.progress-bar {
width: 100%;
  height: 4px;
  background-color: #e9ecef;
  border-radius: 2px;
  margin-bottom: 1.5rem;
  overflow: hidden;
}

.progress {
  height: 100%;
  background: linear-gradient(90deg, #169d53, #28a745);
  transition: width 0.3s ease;
}

.stock-item {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 1.25rem;
  margin: 1rem 0;
}

.item-name {
  font-size: 1.2rem;
  margin: 0 0 1rem 0;
color: #333;
  text-align: center;
}

.stock-details {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.stock-details p {
  margin: 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: white;
  border-radius: 4px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

.critical {
  color: #dc3545;
  font-weight: 600;
  font-size: 1.1rem;
}

.warning {
  color: #ffc107;
  font-weight: 600;
  font-size: 1.1rem;
}

.alert-message {
  margin: 1rem 0 0 0;
  text-align: center;
  color: #666;
  font-style: italic;
}

.table-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #333;
  margin: 2rem 0 1rem;
  text-align: left;
}

.table-header {
  background-color: #f8f9fa;
  border: 1px solid #dee2e6;
  border-bottom: none;
  border-radius: 8px 8px 0 0;
  padding: 1rem;
  margin-bottom: 0;
  text-align: center;
}

.table-title {
  color: #2c3e50;
  font-size: 1.25rem;
  margin: 0;
  padding: 0;
}

.table-container-vaccine,
.table-container-supplies {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.table-wrapper {
  border: 1px solid #dee2e6;
  border-radius: 0 0 8px 8px;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 1rem;
  background-color: #f8f9fa;
  border: 1px solid #dee2e6;
  border-top: none;
  border-radius: 0 0 8px 8px;
}

.pagination-button {
  background-color: #fff;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  padding: 0.5rem 1rem;
  margin: 0 0.25rem;
  cursor: pointer;
  transition: all 0.2s;
}

.pagination-button:hover:not(:disabled) {
  background-color: #169d53;
  color: white;
  border-color: #169d53;
}

.pagination-button:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}

.page-info {
  margin: 0 1rem;
  color: #6c757d;
  font-size: 0.9rem;
}

table {
  border-collapse: collapse;
  width: 100%;
}

thead {
  background-color: #f8f9fa;
}

th, td {
  padding: 1rem;
  text-align: center;
  border-bottom: 1px solid #dee2e6;
}

tr:last-child td {
  border-bottom: none;
}
</style>