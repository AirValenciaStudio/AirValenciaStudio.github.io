# AirValenciaStudio.github.io

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Demo Reel Drones</title>
<style>
  body, html {
    margin: 0;
    padding: 0;
    overflow-x: hidden;
    font-family: Arial, sans-serif;
    background-color: black;
    color: white;
  }

  /* Banner */
  #banner {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 15%;
    background: white;
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 300;
    transition: opacity 0.2s ease, height 0.1s ease;
  }
  #banner img {
    width: 8%;
    max-width: 80%;
    transition: opacity 0.2s ease, width 0.1s ease;
  }

  /* Secciones principales */
  section {
    position: relative;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    padding: 50px 0;
  }

  .video-bg iframe {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%) scale(1);
    width: 100vw;
    height: 56.25vw;
    min-height: 100vh;
    min-width: 177.77vh;
    border: none;
    pointer-events: none;
    transition: transform 0.3s ease;
  }

  /* Galerías PC */
  .gallery-frame {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    z-index: 10;
  }
  .gallery-frame.left { left: 20px; }
  .gallery-frame.right { right: 20px; }

  .video-wrapper {
    display: flex;
    align-items: center;
  }

  .gallery-frame .video-container {
    width: 320px;
    aspect-ratio: 16/9;
    overflow: hidden;
    border-radius: 5px;
  }
  .gallery-frame .video-container iframe {
    width: 100%;
    height: 100%;
    display: none;
    border: none;
  }
  .gallery-frame .video-container iframe.active { display: block; }

  .gallery-frame button {
    background: rgba(255,255,255,0.2);
    border: none;
    padding: 10px;
    cursor: pointer;
    border-radius: 5px;
    color: white;
    font-size: 20px;
    height: 40px;
    width: 40px;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .caption-box {
    text-align: center;
    font-size: 14px;
    margin-top: 5px;
  }

  /* Sección final */
  #cv {
    background: #111;
    color: white;
    padding: 50px;
    text-align: center;
  }
  #cv img {
    width: 180px;
    max-width: 50%;
    border-radius: 100%;
    margin-bottom: 20px;
  }

  .contact-buttons {
    margin-top: 20px;
    display: flex;
    gap: 15px;
    justify-content: center;
    align-items: center;
  }
  .contact-buttons a {
    text-decoration: none;
    color: white;
    background-color: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 255, 255, 0.2);
    padding: 8px 15px;
    border-radius: 50px;
    font-size: 14px;
    transition: background-color 0.3s ease, transform 0.3s ease;
  }
  .contact-buttons a:hover {
    background-color: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
  }

  /* Responsive móvil */
  @media (max-width: 768px) {
    /* Banner */
    #banner { height: 150px; }
    #banner img { width: 150px; }

    /* Videos de fondo centrados */
    .video-bg iframe {
      /* Nueva transformación para centrar y escalar */
      transform: translate(-50%, -50%) scale(1.3);
    }
    
    /* Galerías móviles - Reubicadas abajo a la izquierda */
    .gallery-frame {
      position: absolute;
      top: unset; /* Desactiva la posición superior para que 'bottom' funcione */
      left: 10px; /* Posiciona la galería a 10px del borde izquierdo */
      bottom: 20px; /* Posiciona la galería a 20px del borde inferior */
      transform: none; /* Elimina cualquier transformación de la galería */
      padding: 0;
      background: rgba(0,0,0,0.6);
      border-radius: 8px;
    }
    
    .gallery-frame.left, .gallery-frame.right {
        left: 10px; /* Asegura que todas las galerías estén a la izquierda */
        right: unset; /* Elimina la posición 'right' de la clase .right */
    }

    .video-wrapper {
      flex-direction: row;
      justify-content: center;
      align-items: center;
      margin: 0;
      padding: 0;
    }

    .gallery-frame .video-container {
      width: 120px; /* mismo tamaño que el video móvil */
      height: 67.5px; /* 16:9 */
      margin: 0 5px;
    }

    .gallery-frame button {
      padding: 6px;
      height: 25px;
      width: 25px;
      font-size: 16px;
    }

    .caption-box {
      font-size: 12px;
      margin-top: 3px;
    }
  }

</style>
</head>
<body>

  <div id="banner">
    <img src="logo.png" alt="Mi Logo">
  </div>

  <section>
    <div class="video-bg">
      <iframe src="https://www.youtube.com/embed/gmnu9lHlhXg?autoplay=1&mute=1&loop=1&playlist=gmnu9lHlhXg&controls=0&showinfo=0&modestbranding=1&playsinline=1"
              allow="autoplay; fullscreen" frameborder="0"></iframe>
    </div>
    <div class="gallery-frame left">
      <div class="video-wrapper">
        <button onclick="prevVideo(0)">&#10094;</button>
        <div class="video-container">
          <iframe class="active" src="https://www.youtube.com/embed/batbqoNzK3I" allowfullscreen></iframe>
          <iframe src="https://www.youtube.com/embed/9uohpaq0WCg" allowfullscreen></iframe>
        </div>
        <button onclick="nextVideo(0)">&#10095;</button>
      </div>
      <div class="caption-box">Pilotaje drones estabilizados. Drones <25kg</div>
    </div>
  </section>

  <section>
    <div class="video-bg">
      <iframe src="https://www.youtube.com/embed/LVUPysIitBw?autoplay=1&mute=1&loop=1&playlist=LVUPysIitBw&controls=0&showinfo=0&modestbranding=1&playsinline=1"
              allow="autoplay; fullscreen" frameborder="0"></iframe>
    </div>
    <div class="gallery-frame right">
      <div class="video-wrapper">
        <button onclick="prevVideo(1)">&#10094;</button>
        <div class="video-container">
          <iframe class="active" src="https://www.youtube.com/embed/Xdmio_7TBVs" allowfullscreen></iframe>
          <iframe src="https://www.youtube.com/embed/LVUPysIitBw" allowfullscreen></iframe>
        </div>
        <button onclick="nextVideo(1)">&#10095;</button>
      </div>
      <div class="caption-box">Control de simuladores: Velocidrone, Liftoff, Liftoff Microdrones</div>
    </div>
  </section>

  <section>
    <div class="video-bg">
      <iframe src="https://www.youtube.com/embed/rabDrvUvZGw?autoplay=1&mute=1&loop=1&playlist=rabDrvUvZGw&controls=0&showinfo=0&modestbranding=1&playsinline=1"
              allow="autoplay; fullscreen" frameborder="0"></iframe>
    </div>
    <div class="gallery-frame left">
      <div class="video-wrapper">
        <button onclick="prevVideo(2)">&#10094;</button>
        <div class="video-container">
          <iframe class="active" src="https://www.youtube.com/embed/rabDrvUvZGw" allowfullscreen></iframe>
        </div>
        <button onclick="nextVideo(2)">&#10095;</button>
      </div>
      <div class="caption-box">Manejo de drones FPV</div>
    </div>
  </section>

  <div id="cv">
    <img src="foto.png" alt="Mi Foto">
    <h2>David Ortiz Guiñón</h2>
    <p>Operador de Drones con titulaciones A1/A2/A3, STS 01-02. Configuración de drones con software Betaflight Configurator. Reparación de drones FPV. Nivel B2 inglés, A2 francés.</p>

    <div class="contact-buttons">
      <a href="https://www.instagram.com/air.valencia.studio" target="_blank">Instagram</a>
      <a href="mailto:contacto.air.valencia@gmail.com">Email</a>
    </div>
  </div>

  <script>
    const galleries = document.querySelectorAll('.gallery-frame');
    let indices = [0,0,0];

    function showVideo(gIndex, vIndex) {
      const iframes = galleries[gIndex].querySelectorAll('.video-container iframe');
      iframes.forEach((f,i)=> f.classList.toggle('active', i===vIndex));
    }
    function prevVideo(gIndex) {
      const iframes = galleries[gIndex].querySelectorAll('.video-container iframe');
      indices[gIndex] = (indices[gIndex] - 1 + iframes.length) % iframes.length;
      showVideo(gIndex, indices[gIndex]);
    }
    function nextVideo(gIndex) {
      const iframes = galleries[gIndex].querySelectorAll('.video-container iframe');
      indices[gIndex] = (indices[gIndex] + 1) % iframes.length;
      showVideo(gIndex, indices[gIndex]);
    }

    const banner = document.getElementById('banner');
    const logo = banner.querySelector('img');

    window.addEventListener('scroll', () => {
      const scrollY = window.scrollY;
      const bannerHeight = banner.offsetHeight;

      if (scrollY < bannerHeight / 2) {
        banner.style.opacity = "1";
      } else if (scrollY >= bannerHeight / 2 && scrollY <= bannerHeight) {
        banner.style.opacity = 1 - ((scrollY - bannerHeight/2) / (bannerHeight/2));
      } else {
        banner.style.opacity = "0";
      }

      if (scrollY < bannerHeight) {
        logo.style.opacity = "1";
      } else if (scrollY >= bannerHeight && scrollY <= bannerHeight + 100){
        logo.style.opacity = 1 - ((scrollY - bannerHeight)/100);
      } else {
        logo.style.opacity = "0";
      }
    });
  </script>

</body>
</html>

Air Valencia Studio Portfolio
