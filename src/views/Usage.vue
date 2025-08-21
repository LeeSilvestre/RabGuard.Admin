<template>
  <div>
    <div class="top-container">
      <div class="header-content">
        <div class="title-section">
          <i class="fas fa-clipboard-list"></i>
          <h1>Usage</h1>
        </div>
      </div>
    </div>

    <div class="patients-list-container">
      <div class="title-container">
        <div class="search-section">
          <div class="date-filter">
            <input 
              type="date" 
              v-model="selectedDate"
              :max="minDate"
              class="date-input"
              @change="filterRecords"
            />
          </div>
        </div>
        <div class="action-section">
          <button @click="exportUsagePDF" class="action-button">
            <i class="fas fa-file-export"></i>
            Export
          </button>
        </div>
      </div>

      <div class="table-container">
        <div class="table-wrapper">
          <table v-if="filteredDailyUsage.length > 0">
            <thead>
              <tr>
                <th>NO.</th>
                <th>GENERIC NAME</th>
                <th>BRAND NAME</th>
                <th>ON-HAND STOCKS USED</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(usage, index) in filteredDailyUsage" :key="usage.id">
                <td>{{ index + 1 }}</td>
                <td>{{ getGenericName(usage.vaccine_id) }}</td>
                <td>{{ getBrandName(usage.vaccine_id) }}</td>
                <td>{{ usage.stocks_used }}</td>
              </tr>
            </tbody>
          </table>
          <div v-else class="no-results">
            <div class="no-results-content">
              <i class="fas fa-box"></i>
              <h3>No Usage Data Found</h3>
              <p>No usage records available for the selected date</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
import Swal from 'sweetalert2';
import * as XLSX from 'xlsx';
import { saveAs } from 'file-saver';
import jsPDF from 'jspdf';
import 'jspdf-autotable';

export default {
  name: 'InventoryList',
  data() {
    return {
      selectedDate: "",
      currentPage: 1,
      rowsPerPage: 10,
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
      logoHealthImg: null,
      gapoLogoImg: null,
    };
  },
  mounted() {
    this.fetchInventory();
    this.fetchDailyUsage();
    this.selectedDate = this.getYesterdayDate();
    this.preloadImages();
  },
  computed: {
    minDate() {
      const today = new Date();
      return today.toISOString().split("T")[0];
    },
    filteredDailyUsage() {
      return this.allDailyUsage.filter(usage => usage.date_used === this.selectedDate);
    }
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
    getYesterdayDate() {
      const yesterday = new Date();
      yesterday.setDate(yesterday.getDate() - 1);
      return yesterday.toISOString().split("T")[0]; // Format YYYY-MM-DD
    },
    getGenericName(vaccineId) {
      const vaccine = this.inventory.find(item => item.vaccine_id === vaccineId);
      return vaccine ? vaccine.generic_name : "Unknown";
    },
    getBrandName(vaccineId) {
      const vaccine = this.inventory.find(item => item.vaccine_id === vaccineId);
      return vaccine ? vaccine.brand_name : "Unknown";
    },
    openAddModal() {
      this.showAddModal = true;
    },
    closeAddModal() {
      this.showAddModal = false;
      this.newVaccine = { generic_name: '', brand_name: '', hand_stocks: '', warning: '' };
    },
    async submitNewVaccine() {
      if (!this.newVaccine.generic_name || !this.newVaccine.brand_name || this.newVaccine.hand_stocks <= 0 || this.newVaccine.warning <= 0) {
        Swal.fire('Error', 'Please fill in all fields with valid values.', 'error');
        return;
      }
      this.newVaccine.total = this.newVaccine.hand_stocks;
      try {
        await axios.post('http://127.0.0.1:8000/api/inventory', this.newVaccine);
        Swal.fire('Success', 'Vaccine added successfully!', 'success');
        this.fetchInventory();
        this.closeAddModal();
      } catch (error) {
        console.error('Error adding vaccine:', error);
        Swal.fire('Error', 'Failed to add vaccine.', 'error');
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
        this.inventory = response.data;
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
    exportToExcel() {
      if (!this.selectedDate) {
        Swal.fire('Error', 'Please select a date to export data.', 'error');
        return;
      }
      
      if (this.filteredDailyUsage.length === 0) {
        Swal.fire('Error', 'No data available for the selected date.', 'error');
        return;
      }

      const data = this.filteredDailyUsage.map((usage, index) => ({
        "NO.": index + 1,
        "GENERIC NAME": this.getGenericName(usage.vaccine_id),
        "BRAND NAME": this.getBrandName(usage.vaccine_id),
        "ON-HAND STOCKS USED": usage.stocks_used,
      }));

      const ws = XLSX.utils.json_to_sheet(data);
      const columnWidths = [
        { wch: 5 },   // NO.
        { wch: 30 },  // GENERIC NAME
        { wch: 20 },  // BRAND NAME
        { wch: 20 }   // ON-HAND STOCKS USED
      ];
      ws['!cols'] = columnWidths;
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, ws, "Daily Usage");

      const fileName = `${this.selectedDate} Usage.xlsx`;
      const excelBuffer = XLSX.write(wb, { bookType: 'xlsx', type: 'array' });
      const fileData = new Blob([excelBuffer], { type: "application/octet-stream" });
      saveAs(fileData, fileName);
    },
    exportUsagePDF() {
      const doc = new jsPDF();
      const pageWidth = doc.internal.pageSize.getWidth();
      if (this.logoHealthImg) {
    doc.addImage(this.logoHealthImg, 'PNG', 10, 10, 30, 30);
  }
  if (this.gapoLogoImg) {
    doc.addImage(this.gapoLogoImg, 'PNG', pageWidth - 40, 10, 30, 30);
  }
      const today = new Date().toLocaleDateString('en-US', {
        year: 'numeric', month: 'long', day: 'numeric'
      });

      doc.setFontSize(10);
      doc.text('Department of Health - Center for Health Development', pageWidth / 2, 15, null, null, 'center');
      doc.text('Olongapo ABTC Combined Usage & Inventory Reports', pageWidth / 2, 20, null, null, 'center');
      doc.text(`Date: ${today}`, pageWidth / 2, 25, null, null, 'center');

      let yOffset = 60;

      const addTableTitle = (text) => {
        doc.setFontSize(11);
        doc.text(text, 15, yOffset);
        yOffset += 6;
      };

      const formatTableData = (entries) => {
        const data = entries.map((row, idx) => {
          const values = Object.values(row);
          return [idx + 1, ...values];
        });
        if (entries.length > 0 && Object.values(entries[0]).every(val => !isNaN(parseFloat(val)))) {
          const totals = Object.values(entries[0]).map((_, i) =>
            entries.reduce((sum, row) => sum + parseFloat(Object.values(row)[i] || 0), 0)
          );
          data.push(['', 'TOTAL', ...totals]);
        }
        return data;
      };

      // ——— 1. Monthly Usage Summary (Deduplicated) ———
      const usage = this.allDailyUsage;

      const getLatestMonth = () => {
        const years = usage.map(u => new Date(u.date_used).getFullYear());
        const latestYear = Math.max(...years);
        const latestMonth = Math.max(
          ...usage
            .filter(u => new Date(u.date_used).getFullYear() === latestYear)
            .map(u => new Date(u.date_used).getMonth())
        );
        return { latestYear, latestMonth };
      };

      const { latestYear, latestMonth } = getLatestMonth();
      const filteredUsage = usage.filter(u => {
        const d = new Date(u.date_used);
        return d.getMonth() === latestMonth && d.getFullYear() === latestYear;
      });

      // Group by vaccine_id and sum stocks_used
      const usageMap = new Map();
      filteredUsage.forEach(u => {
        if (usageMap.has(u.vaccine_id)) {
          usageMap.get(u.vaccine_id).stocks_used += u.stocks_used;
        } else {
          usageMap.set(u.vaccine_id, {
            'Generic Name': this.getGenericName(u.vaccine_id),
            'Brand Name': this.getBrandName(u.vaccine_id),
            'Stocks Used This Month': u.stocks_used
          });
        }
      });

      const usageSummaryRows = Array.from(usageMap.values());

      const monthName = new Date(latestYear, latestMonth).toLocaleString('default', { month: 'long' });
      addTableTitle(`Monthly Usage Summary for ${monthName} ${latestYear}`);
      doc.autoTable({
        startY: yOffset,
        head: [['No.', 'Generic Name', 'Brand Name', 'Stocks Used This Month']],
        body: formatTableData(usageSummaryRows),
        theme: 'grid',
        headStyles: { fillColor: [22, 160, 133] },
        styles: { halign: 'center', fontSize: 9 }
      });

      yOffset = doc.lastAutoTable.finalY + 10;

      // ——— 2. Reorder Alert ———
      const reorderRows = this.inventory
        .filter(i => parseFloat(i.hand_stocks) <= parseFloat(i.warning))
        .map(i => ({
          'Generic Name': i.generic_name,
          'Brand Name': i.brand_name,
          'Hand Stocks': i.hand_stocks,
          'Warning Level': i.warning
        }));

      addTableTitle('Reorder Alert');
      doc.autoTable({
        startY: yOffset,
        head: [['No.', 'Generic Name', 'Brand Name', 'Hand Stocks', 'Warning Level']],
        body: formatTableData(reorderRows),
        theme: 'grid',
        headStyles: { fillColor: [231, 76, 60] },
        styles: { halign: 'center', fontSize: 9 }
      });

      yOffset = doc.lastAutoTable.finalY + 10;
      if (yOffset > doc.internal.pageSize.height - 60) {
        doc.addPage();
        yOffset = 20;
      }

      // ——— 3. Drug Utilization ———
      const totals = {};
      this.allDailyUsage.forEach(u => {
        totals[u.vaccine_id] = (totals[u.vaccine_id] || 0) + parseFloat(u.stocks_used);
      });

      const utilRows = Object.entries(totals).map(([vid, total]) => ({
        'Generic Name': this.getGenericName(+vid),
        'Brand Name': this.getBrandName(+vid),
        'Total Used': total.toFixed(0)
      }));

      addTableTitle('Utilization');
      doc.autoTable({
        startY: yOffset,
        head: [['No.', 'Generic Name', 'Brand Name', 'Total Used']],
        body: formatTableData(utilRows),
        theme: 'grid',
        headStyles: { fillColor: [41, 128, 185] },
        styles: { halign: 'center', fontSize: 9 }
      });

      // Save
      doc.save(`ABTC_Usage_Inventory_Report_${this.selectedDate || today}.pdf`);
    },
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
  margin: -1rem 2rem 0;
}

.title-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0;
  margin-bottom: 1rem;
}

.search-section {
  flex: 1;
  max-width: 600px;
  display: flex;
  justify-content: flex-start;
  align-items: center;
}

.date-filter {
  width: 100%;
  max-width: 300px;
}

.date-input {
  padding: 0 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  font-size: 0.95rem;
  background-color: #f8f9fa;
  line-height: 42px;
  height: 42px;
  width: 100%;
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
  height: 42px;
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
</style>