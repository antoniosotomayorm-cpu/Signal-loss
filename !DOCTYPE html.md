<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Signal Loss Calculator</title>  
  <style>  
    body {  
      font-family: Arial, sans-serif;  
      max-width: 500px;  
      margin: 40px auto;  
    }  
    label {  
      display: block;  
      margin-top: 15px;  
    }  
    input, button {  
      width: 100%;  
      padding: 8px;  
      margin-top: 5px;  
    }  
    .result {  
      margin-top: 20px;  
      font-weight: bold;  
    }  
  </style>  
</head>  
<body>  
  
  <h2>Signal Loss Calculator</h2>  
  
  <label>  
    Power Level at Tap (dBmV)  
    <input type="number" id="inputPower" step="0.1">  
  </label>  
  
  <label>  
    Distance (feet)  
    <input type="number" id="distance">  
  </label>  
  
  <label>  
    Frequency (MHz)  
    <input type="number" id="frequency">  
  </label>  
  
  <button onclick="calculateLoss()">Calculate</button>  
  
  <div class="result" id="output"></div>  
  
  <script>  
    // RG-6 cable loss chart (dB per 100 ft)  
    const cableLossChart = {  
      50: 1.5,  
      100: 2.0,  
      200: 3.0,  
      400: 4.5,  
      550: 5.5,  
      750: 6.5,  
      1000: 8.0  
    };  
  
    function getCableLoss(frequency) {  
      const frequencies = Object.keys(cableLossChart)  
        .map(Number)  
        .sort((a, b) => a - b);  
  
      for (let i = frequencies.length - 1; i >= 0; i--) {  
        if (frequency >= frequencies[i]) {  
          return cableLossChart[frequencies[i]];  
        }  
      }  
      return cableLossChart[frequencies[0]];  
    }  
  
    function calculateLoss() {  
      const inputPower = parseFloat(document.getElementById("inputPower").value);  
      const distance = parseFloat(document.getElementById("distance").value);  
      const frequency = parseFloat(document.getElementById("frequency").value);  
  
      if (isNaN(inputPower) || isNaN(distance) || isNaN(frequency)) {  
        document.getElementById("output").textContent =  
          "Please enter all values.";  
        return;  
      }  
  
      const lossPer100ft = getCableLoss(frequency);  
      const totalLoss = (distance / 100) * lossPer100ft;  
      const finalPower = inputPower - totalLoss;  
  
      document.getElementById("output").innerHTML = `  
        Cable Loss: ${lossPer100ft.toFixed(2)} dB / 100 ft<br>  
        Total Loss: ${totalLoss.toFixed(2)} dB<br>  
        Final Signal Level: ${finalPower.toFixed(2)} dBmV  
      `;  
    }  
  </script>  
  
</body>  
</html>  
