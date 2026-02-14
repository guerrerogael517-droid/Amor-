document.getElementById('heartSize').addEventListener('input', (e) => {
            parameters.heartSize = parseFloat(e.target.value);
            generateHearts();
        });

        document.getElementById('centerHeartSize').addEventListener('input', (e) => {
            parameters.centerHeartSize = parseFloat(e.target.value);
            generateHearts();
        });

        document.getElementById('heartSpeed').addEventListener('input', (e) => {
            parameters.autoRotateSpeed = parseFloat(e.target.value);
            controls.autoRotateSpeed = parameters.autoRotateSpeed;
        });

        document.getElementById('starBrightness').addEventListener('input', (e) => {
            parameters.starOpacity = parseFloat(e.target.value);
            starfield.material.opacity = parameters.starOpacity;
        });

        document.getElementById('textOpacity').addEventListener('input', (e) => {
            parameters.textOpacity = parseFloat(e.target.value);
            textSprites.forEach(s => s.material.opacity = parameters.textOpacity);
        });

        document.getElementById('autoRotateToggle').addEventListener('change', (e) => {
            parameters.autoRotate = e.target.checked;
            controls.autoRotate = parameters.autoRotate;
        });

        document.querySelectorAll('.color-option').forEach(option => {
            option.addEventListener('click', () => {
                document.querySelectorAll('.color-option').forEach(opt => opt.classList.remove('active'));
                option.classList.add('active');
                parameters.insideColor = option.dataset.color;
                parameters.outsideColor = option.dataset.color;
                generateHearts();
            });
        });

        const clock = new THREE.Clock();
        const tick = () => {
            const elapsedTime = clock.getElapsedTime();
            controls.update();

            textSprites.forEach(sprite => sprite.lookAt(camera.position));
            heartStructures.forEach(heart => heart.lookAt(camera.position));
            if (centerHeart) centerHeart.lookAt(camera.position);
            heartCoreSystems.forEach((core, index) => {
                if (heartStructures[index]) {
                    core.position.copy(heartStructures[index].position);
                    core.lookAt(camera.position);
                }
            });
            heartTexts.forEach((text, index) => {
                if (heartStructures[index]) {
                    text.position.copy(heartStructures[index].position);
                    text.lookAt(camera.position);
                }
            });
            if (nucleusParticles) nucleusParticles.lookAt(camera.position);

            const starGeometry = starfield.geometry;
            const starSizes = starGeometry.attributes.size.array;
            for (let i = 0; i < starSizes.length; i++) {
                const pulse = Math.sin(elapsedTime * 0.5 + i * 0.01) * 0.2 + 0.8;
                starSizes[i] = (0.2 + Math.random() * 0.4) * pulse;
            }
            starGeometry.attributes.size.needsUpdate = true;

            renderer.render(scene, camera);
            window.requestAnimationFrame(tick);
        };

        tick();
    </script>
</body>
</html>
</head>
<body>
    <audio id="bg-music" loop autoplay>
        <source src="https://github.com/Gon-p/G-/raw/refs/heads/main/adore%20-%20_did%20i%20tell%20u%20that%20i%20miss%20u_%20(lyric%20video).m4a" type="audio/mpeg">
        Tu navegador no soporta el elemento de audio.
    </audio>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const body = document.body;
            const audio = document.getElementById('bg-music');
            
            // Configurar audio
            audio.volume = 0.4;
            audio.play().catch(e => console.log("La reproducción automática no está permitida"));

 document.addEventListener('click', function() {
                audio.play().catch(e => console.log("Audio no pudo reproducirse"));
            }, { once: true });
        });
    </script>
</body>
