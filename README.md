<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NECC Egg Price & Volume Calculator</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: #f4f6f9;
            color: #333;
            padding: 20px;
            display: flex;
            justify-content: center;
        }
        .calculator-card {
            background: #ffffff;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            width: 100%;
            max-width: 480px;
            padding: 25px;
        }
        h2 {
            margin-top: 0;
            color: #1a365d;
            text-align: center;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 15px;
        }
        .form-group {
            margin-bottom: 18px;
        }
        label {
            display: block;
            font-weight: 600;
            margin-bottom: 6px;
            color: #4a5568;
            font-size: 14px;
        }
        select, input {
            width: 100%;
            padding: 10px;
            border: 1px solid #cbd5e0;
            border-radius: 6px;
            font-size: 16px;
            box-sizing: border-box;
            background-color: #fff;
        }
        select:focus, input:focus {
            outline: none;
            border-color: #3182ce;
            box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.5);
        }
        .results-box {
            background-color: #ebf8ff;
            border: 1px solid #bee3f8;
            border-radius: 8px;
            padding: 15px;
            margin-top: 20px;
        }
        .result-row {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px dashed #cbd5e0;
        }
        .result-row:last-child {
            border-bottom: none;
            font-weight: bold;
            font-size: 18px;
            color: #2b6cb0;
            padding-top: 12px;
        }
        .note {
            font-size: 12px;
            color: #718096;
            margin-top: 15px;
            text-align: center;
        }
    </style>
</head>
<body>

<div class="calculator-card">
    <h2>🥚 NECC Egg Calculator</h2>
    
    <!-- City Selection -->
    <div class="form-group">
        <label for="citySelect">Select City / Mandi:</label>
        <select id="citySelect" onchange="updateCityPrice()">
            <option value="7.10">Bengaluru (₹7.10)</option>
            <option value="6.50">Hyderabad (₹6.50)</option>
            <option value="6.40">East Godavari (₹6.40)</option>
            <option value="6.60">Vijayawada (₹6.60)</option>
            <option value="7.20">Mumbai (₹7.20)</option>
            <option value="7.20">Chennai (₹7.20)</option>
            <option value="6.40">Delhi (₹6.40)</option>
            <option value="custom">-- Custom Price --</option>
        </select>
    </div>

    <!-- Base Price Entry -->
    <div class="form-group">
        <label for="basePrice">Base Price Per Egg (₹):</label>
        <input type="number" id="basePrice" step="0.01" value="7.10" oninput="calculateTotal()">
    </div>

    <!-- Volume / Quantity Entry -->
    <div class="form-group">
        <label for="calcType">Select Quantity Type:</label>
        <select id="calcType" onchange="calculateTotal()">
            <option value="1">Single Eggs (Pieces)</option>
            <option value="30">Trays (30 Eggs each)</option>
            <option value="210">Peti / Crates (210 Eggs each)</option>
        </select>
    </div>

    <div class="form-group">
        <label for="quantity">Enter Quantity:</label>
        <input type="number" id="quantity" value="1" min="1" oninput="calculateTotal()">
    </div>

    <!-- Output Display -->
    <div class="results-box">
        <div class="result-row">
            <span>Price per Tray (30 Pcs):</span>
            <span id="trayPrice">₹0.00</span>
        </div>
        <div class="result-row">
            <span>Price per Peti (210 Pcs):</span>
            <span id="petiPrice">₹0.00</span>
        </div>
        <div class="result-row">
            <span>Total Eggs Ordered:</span>
            <span id="totalEggs">0 Pcs</span>
        </div>
        <div class="result-row">
            <span>Total Amount:</span>
            <span id="totalAmount">₹0.00</span>
        </div>
    </div>

    <div class="note">
        * Preloaded with local market metrics. Manually adjust the base price as daily NECC updates drop.
    </div>
</div>

<script>
function updateCityPrice() {
    const cityDropdown = document.getElementById("citySelect");
    const basePriceInput = document.getElementById("basePrice");
    
    if (cityDropdown.value !== "custom") {
        basePriceInput.value = cityDropdown.value;
        basePriceInput.readOnly = false;
    } else {
        basePriceInput.placeholder = "Enter rate";
    }
    calculateTotal();
}

function calculateTotal() {
    const basePrice = parseFloat(document.getElementById("basePrice").value) || 0;
    const calcType = parseInt(document.getElementById("calcType").value);
    const quantity = parseFloat(document.getElementById("quantity").value) || 0;

    // Calculate structural metrics
    const pricePerTray = basePrice * 30;
    const pricePerPeti = basePrice * 210;
    const totalEggsCount = quantity * calcType;
    const finalBill = totalEggsCount * basePrice;

    // Render values
    document.getElementById("trayPrice").innerText = "₹" + pricePerTray.toFixed(2);
    document.getElementById("petiPrice").innerText = "₹" + pricePerPeti.toFixed(2);
    document.getElementById("totalEggs").innerText = totalEggsCount.toLocaleString('en-IN') + " Pcs";
    document.getElementById("totalAmount").innerText = "₹" + finalBill.toLocaleString('en-IN', {minimumFractionDigits: 2, maximumFractionDigits: 2});
}

// Initial calculation run on page load
calculateTotal();
</script>

</body>
</html>
