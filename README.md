# car
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Random Car Picker</title>
<style>
  body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
    background: #1e1e24;
    font-family: 'Segoe UI', Arial, sans-serif;
  }

  .card {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 340px;
  }

  h1 {
    color: white;
    font-size: 26px;
    margin-bottom: 20px;
  }

  #preview {
    width: 280px;
    height: 160px;
    border-radius: 10px;
    border: 2px solid #444;
    background: #2a2a32;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  #nameLabel {
    color: white;
    font-family: Consolas, monospace;
    font-size: 22px;
    font-weight: bold;
    margin-top: 18px;
    text-align: center;
  }

  .buttons {
    display: flex;
    gap: 12px;
    margin-top: 20px;
  }

  button {
    padding: 12px 22px;
    font-size: 15px;
    font-weight: bold;
    border: none;
    border-radius: 6px;
    background: #3a3a44;
    color: white;
    cursor: pointer;
  }

  button:hover {
    background: #4a4a56;
  }

  #copiedLabel {
    color: #7dff9a;
    font-size: 13px;
    margin-top: 14px;
    height: 16px;
  }

  #wheelFront, #wheelBack {
    transition: transform 0.2s ease;
  }
</style>
</head>
<body>

  <div class="card">
    <h1>Random Car</h1>

    <div id="preview">
      <svg id="carSvg" width="220" height="110" viewBox="0 0 220 110">
        <!-- shadow -->
        <ellipse cx="110" cy="98" rx="95" ry="8" fill="black" opacity="0.25"/>
        <!-- body -->
        <path id="carBody" d="M15,75 L15,55 Q15,45 30,42 L60,42 L80,20 L150,20 L175,42 L195,42
                              Q210,45 210,55 L210,75 Z" fill="#d64545" stroke="#222" stroke-width="2"/>
        <!-- windows -->
        <path d="M85,24 L145,24 L162,42 L70,42 Z" fill="#bfe3f2" stroke="#222" stroke-width="1.5"/>
        <!-- wheels -->
        <circle id="wheelFront" cx="60" cy="80" r="16" fill="#1a1a1a"/>
        <circle cx="60" cy="80" r="6" fill="#888"/>
        <circle id="wheelBack" cx="165" cy="80" r="16" fill="#1a1a1a"/>
        <circle cx="165" cy="80" r="6" fill="#888"/>
        <!-- headlight / taillight -->
        <rect x="200" y="50" width="8" height="8" fill="#ffe27a"/>
        <rect x="14" y="50" width="8" height="8" fill="#ff5a5a"/>
      </svg>
    </div>

    <div id="nameLabel">Red Sedan</div>

    <div class="buttons">
      <button onclick="randomize()">Randomize</button>
      <button onclick="copyName()">Copy Name</button>
    </div>
    <div id="copiedLabel"></div>
  </div>

  <script>
    const colors = [
      { name: "Red", hex: "#d64545" },
      { name: "Blue", hex: "#3d6fd6" },
      { name: "Black", hex: "#1c1c22" },
      { name: "White", hex: "#eaeaea" },
      { name: "Yellow", hex: "#e6c93d" },
      { name: "Green", hex: "#3d9e5a" },
      { name: "Silver", hex: "#a8adb5" },
      { name: "Orange", hex: "#e07a2c" },
      { name: "Purple", hex: "#8b4fc9" },
      { name: "Teal", hex: "#2fa6a1" },
    ];

    // real car makes & models -- paired with a generic silhouette below,
    // not an exact reproduction of any specific vehicle's design
    const carModels = [
      { name: "Toyota Corolla",        path: "M15,75 L15,55 Q15,45 30,42 L60,42 L80,20 L150,20 L175,42 L195,42 Q210,45 210,55 L210,75 Z" },
      { name: "Honda Civic",           path: "M15,75 L15,55 Q15,45 30,42 L65,42 L85,20 L150,20 L175,42 Q195,45 200,55 L200,75 Z" },
      { name: "Ford F-150",            path: "M10,75 L10,55 Q10,45 25,42 L55,42 L75,20 L120,20 L120,42 L200,42 Q212,45 212,58 L212,75 Z" },
      { name: "Jeep Wrangler",         path: "M12,75 L12,50 Q12,38 28,36 L60,36 L78,18 L152,18 L172,36 L195,36 Q210,38 210,50 L210,75 Z" },
      { name: "Ford Mustang",          path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "Chevrolet Camaro",      path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "Dodge Charger",         path: "M15,75 L15,55 Q15,45 30,42 L60,42 L80,20 L150,20 L175,42 L195,42 Q210,45 210,55 L210,75 Z" },
      { name: "Tesla Model 3",         path: "M15,75 L15,55 Q15,45 30,42 L65,42 L85,20 L150,20 L175,42 Q195,45 200,55 L200,75 Z" },
      { name: "Porsche 911",           path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "BMW M3",                path: "M15,75 L15,55 Q15,45 30,42 L60,42 L80,20 L150,20 L175,42 L195,42 Q210,45 210,55 L210,75 Z" },
      { name: "Audi R8",               path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "Subaru Outback",        path: "M12,75 L12,50 Q12,38 28,36 L60,36 L78,18 L152,18 L172,36 L195,36 Q210,38 210,50 L210,75 Z" },
      { name: "Mazda MX-5 Miata",      path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "Volkswagen Golf",       path: "M15,75 L15,55 Q15,45 30,42 L65,42 L85,20 L150,20 L175,42 Q195,45 200,55 L200,75 Z" },
      { name: "Nissan GT-R",           path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "Chevrolet Corvette",    path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "Toyota Supra",          path: "M18,78 L18,60 Q18,50 35,46 L65,46 L90,24 L140,24 L170,46 L198,46 Q210,50 210,60 L210,78 Z" },
      { name: "Honda Accord",          path: "M15,75 L15,55 Q15,45 30,42 L60,42 L80,20 L150,20 L175,42 L195,42 Q210,45 210,55 L210,75 Z" },
      { name: "Hyundai Elantra",       path: "M15,75 L15,55 Q15,45 30,42 L65,42 L85,20 L150,20 L175,42 Q195,45 200,55 L200,75 Z" },
      { name: "Kia Telluride",         path: "M12,75 L12,50 Q12,38 28,36 L60,36 L78,18 L152,18 L172,36 L195,36 Q210,38 210,50 L210,75 Z" },
      { name: "Chevrolet Silverado",   path: "M10,75 L10,55 Q10,45 25,42 L55,42 L75,20 L120,20 L120,42 L200,42 Q212,45 212,58 L212,75 Z" },
      { name: "Ram 1500",              path: "M10,75 L10,55 Q10,45 25,42 L55,42 L75,20 L120,20 L120,42 L200,42 Q212,45 212,58 L212,75 Z" },
      { name: "Volkswagen Bus",        path: "M12,75 L12,42 Q12,20 32,20 L190,20 Q210,20 210,42 L210,75 Z" },
      { name: "Mercedes-Benz Sprinter", path: "M12,75 L12,42 Q12,20 32,20 L190,20 Q210,20 210,42 L210,75 Z" },
      { name: "Land Rover Defender",   path: "M12,75 L12,50 Q12,38 28,36 L60,36 L78,18 L152,18 L172,36 L195,36 Q210,38 210,50 L210,75 Z" },
    ];

    let currentModel = carModels[0];

    function randomize() {
      const color = colors[Math.floor(Math.random() * colors.length)];
      currentModel = carModels[Math.floor(Math.random() * carModels.length)];

      document.getElementById("carBody").setAttribute("fill", color.hex);
      document.getElementById("carBody").setAttribute("d", currentModel.path);
      document.getElementById("nameLabel").textContent = currentModel.name;
      document.getElementById("copiedLabel").textContent = "";

      // little bounce animation
      const svg = document.getElementById("carSvg");
      svg.style.transform = "translateY(-8px)";
      setTimeout(() => { svg.style.transform = "translateY(0)"; }, 150);
      svg.style.transition = "transform 0.15s ease";
    }

    function copyName() {
      const text = document.getElementById("nameLabel").textContent;
      navigator.clipboard.writeText(text).then(() => {
        document.getElementById("copiedLabel").textContent = `Copied "${text}"!`;
      });
    }

    document.addEventListener("keydown", (e) => {
      if (e.code === "Space") {
        e.preventDefault();
        randomize();
      }
    });

    randomize();
  </script>

</body>
</html>
