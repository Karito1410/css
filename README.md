/* Reset y Base Styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

@import url('https://fonts.googleapis.com/css2?family=Story+Script&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Archivo+Black&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Archivo+Black&family=Roboto+Slab:wght@100..900&display=swap');
            
body {
    /*Tipo de letra y Color del titulo*/
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    color: rgb(0, 0, 0);
    
    /*background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);*/
}

/* Header */
.header {
    background: rgba( black, black, blue, alpha);
    backdrop-filter: blur(10px);
    padding: 1rem 0;
    position: fixed;
    width: 100%;
    top: 0;
    z-index: 1000;
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);}
   
/*  Modal Login  */
.modal {
  display: none;
  position: fixed;
  z-index: 2000;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.5);
}

.modal-content {
  background: #fff;
  margin: 10% auto;
  padding: 2rem;
  border-radius: 10px;
  width: 300px;
  text-align: center;
  position: relative;
}

.modal-content h2 {
  margin-bottom: 1rem;
}

.modal-content input {
  width: 100%;
  margin-bottom: 1rem;
  padding: 0.8rem;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.modal-content button {
  width: 100%;
}

.close {
  position: absolute;
  top: 10px;
  right: 15px;
  font-size: 22px;
  cursor: pointer;
}

/* ===== Dashboard ===== */
.admin-dashboard {
  display: flex;
  height: 100vh;
  background: #f4f6f9;
}

.sidebar {
  width: 220px;
  background: #020E57;
  color: white;
  padding: 2rem 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.sidebar h3 {
  margin-bottom: 1rem;
  text-align: center;
}

.sidebar a {
  color: white;
  text-decoration: none;
  padding: 0.7rem 1rem;
  border-radius: 5px;
  transition: background 0.3s;
}

.sidebar a:hover {
  background: #f303cf;
}

.dashboard-content {
  flex: 1;
  padding: 2rem;
  overflow-y: auto;
}

.dashboard-content header {
  margin-bottom: 2rem;
}

.panel-section {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0px 4px 8px rgba(0,0,0,0.1);
}

.nav {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items:center;
    padding: 0 2rem;
    position: relative;
}
/*Tamaño de donde esta el logo y el titulo*/
.logo {
    font-size: 1.8rem;
    font-weight: bold;
    color: #221c78;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 2rem;
}

.nav-links a {
    text-decoration: none;
    color: #333;
    font-weight: 500;
    transition: color 0.3s ease;
}

.nav-links a:hover {
    color: #1134cf;
}

.sesion{
    color: #fff !important;
    background: linear-gradient(120deg,rgb(255, 0, 183) 0%, rgba(95, 131, 177, 1) 73%);
    padding: 10px;
    border-radius: 25px;
}


/* Mobile Menu */
.mobile-menu-btn {
    display: none;
    flex-direction: column;
    cursor: pointer;
    padding:5px;
}

.mobile-menu-btn span {
    width: 25px;
    height: 3px;
    background: #333;
    margin: 3px 0;
    transition: 0.3s;
    border-radius: 2px;
}

.mobile-menu-btn.active span:nth-child(1) {
    transform: rotate(-45deg) translate(-5px, 6px);
}

.mobile-menu-btn.active span:nth-child(2) {
    opacity: 0;
}

.mobile-menu-btn.active span:nth-child(3) {
    transform: rotate(45deg) translate(-5px, -6px);
}

.mobile-menu {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    width: 100%;
    background: white;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    padding: 1rem 0;
    opacity: 0;
    transform: translateY(-10px);
    transition: all 0.3s ease;
}

.mobile-menu.active {
    display: block;
    opacity: 1;
    transform: translateY(0);
}

.mobile-menu a {
    display: block;
    padding: 1rem 2rem;
    text-decoration: none;
    color: #333;
    border-bottom: 1px solid #eee;
    transition: back-ground 0.3s ease;
}

.mobile-menu a:last-child {
    border-bottom: none;
}

.mobile-menu a:hover {
    background: #f8f9fa;
    color: #667eea;
}

.mobile-menu .sesion:hover{
    color:red !important;
}

/* Hero Section */
.hero {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: #000;
    position: relative;
    overflow: hidden;
    background-image: url("../img/fondo3.png.jpg");
    background-size: cover;
    background-repeat: no-repeat;
    
}

.hero-content {
    max-width: 800px;
    padding: 0 2rem;
    z-index: 2;
    animation: fadeInUp 1s ease-out;
    backdrop-filter: blur(10px);
    
}
.hero-content2 {
    margin-top: 445px;
    display: flex; 
    position: absolute; 
    
}

.hero h1 {
    font-size: 58px !important;
    margin-bottom: 1rem;
    font-weight: 700;
    color: #000;
    text-shadow: -3px 2px 8px #fff;
    font-family:('https://fonts.googleapis.com/css2?family=Archivo+Black&display=swap'); ;
    font-weight: 400;
  font-style: normal;
   border-radius: 20px;

            
}

.hero p {
    font-size: 2.3rem !important;
    margin-bottom: 2rem;
    /*opacity: 0.9;*/
    text-shadow: -3px 2px 8px #fff;
    font-family: "Story Script", sans-serif;
}

.btn {
    display: inline-block;
    padding: 1rem 2rem;
    background: linear-gradient(90deg,rgb(255, 0, 183) 0%, rgba(95, 131, 177, 1) 63%);
    color: white;10
    text-decoration: none;
    border-radius: 50px;
    font-weight: 600;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    box-shadow: 0 4px 15px #020E57;
    
}

.btn:hover {
    transform: translateY(-10px);
    box-shadow: 0 6px 25px #f303cf;
}

/* Floating Elements */
.floating-elements {
    position: absolute;
    width: 100%;
    height: 100%;
    top: 0;
    left: 0;
}

.floating-circle {
    position: absolute;
    border-radius: 100%;
    background: rgba(255, 255, 255, 0.1);
    animation: float 6s ease-in-out infinite;
}

.floating-circle:nth-child(1) {
    width: 80px;
    height: 80px;
    top: 20%;
    left: 10%;
    animation-delay: 0s;
}

.floating-circle:nth-child(2) {
    width: 120px;
    height: 120px;
    top: 60%;
    right: 10%;
    animation-delay: 2s;
}

.floating-circle:nth-child(3) {
    width: 60px;
    height: 60px;
    top: 40%;
    left: 80%;
    animation-delay: 4s;
}

/* Seccion de los productos */
.products {
    padding: 5rem 0;
    background: rgb(255, 165, 246);
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
}
/*Lugar de "Nuestros Productos"*/
.section-title {
    text-align: center;
    font-size: 2.5rem;
    /*Distancai entre el titulo y los botones hacia los productos*/
    margin-bottom: 3rem;
    color: #333;
    position: relative;
}

.section-title::after {
    content: '';
    /*Subrrayado de "Nuestros Productos"*/
    width: 80px;
    height: 4px;
    background: linear-gradient(45deg, #667eea, #764ba2);
    display: block;
    margin: 1rem auto;
    border-radius: 2px;
}
/*Configuración de los cuadros de productos*/
.products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    margin-top: 3rem;
}

.product-card {
    background: rgb(255, 255, 255);
    border-radius: 20px;
    padding: 2rem;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    text-align: center;
}
/*Transición y sobra de los contenedores*/
.product-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 40px rgba(152, 98, 185, 0.892);
}
/*Tamaño y separación del icono de la información*/
.product-icon {
    width: 80px;
    height: 80px;
    background: linear-gradient(90deg,rgb(215, 0, 0) 0%, rgb(230, 0, 255) 63%);
    border-radius: 50%;
    margin: 0 auto 2.5rem;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 2rem;
    color: white;
}
/*Color de letra de los contenedores de productos*/
.product-card h3 {
    font-size: 1.5rem;
    margin-bottom: 1rem;
    color: #2b2121;
}

.product-card p {
    color: #666;
    margin-bottom: 1.5rem;
}

.price {
    font-size: 1.8rem;
    font-weight: bold;
    color: #7b0b9d;
    margin-bottom: 1rem;
}

/* About Section */
.about {
    padding: 5rem 0;
    background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
}

.about-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    align-items: center;
}

.about-text h2 {
    font-size: 2.5rem;
    margin-bottom: 1.5rem;
    color: #75807f;
}

.about-text p {
    font-size: 1.1rem;
    color: #524a4a;
    margin-bottom: 1.5rem;
}

.about-image {
    background:linear-gradient(black, pink, blue);
    border-radius: 1px;
    height: 1px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: 4rem;
}

/* Contact Section */
.contact {
    padding: 5rem 0;
    background: #333;
    color: white;
}

.contact-content {
    text-align: center;
}

.contact h2 {
    font-size: 2.5rem;
    margin-bottom: 1.5rem;
}

.contact p {
    font-size: 1.2rem;
    margin-bottom: 2rem;
    opacity: 0.9;
}

.contact-form {
    max-width: 600px;
    margin: 0 auto;
    display: grid;
    gap: 1.5rem;
}

.form-group {
    display: grid;
    gap: 1rem;
}

.form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
}

input, textarea {
    padding: 1rem;
    border: none;
    border-radius: 10px;
    font-size: 1rem;
    background: rgba(255, 255, 255, 0.1);
    color: white;
    backdrop-filter: blur(10px);
}

input::placeholder, textarea::placeholder {
    color: rgba(255, 255, 255, 0.7);
}

textarea {
    resize: vertical;
    min-height: 120px;
}

.btn-submit {
    background: linear-gradient(120deg,rgba(33, 39, 123, 1) 0%, rgba(95, 131, 177, 1) 73%);
    padding: 1rem 2rem;
    border: none;
    border-radius: 50px;
    color: white;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
}

.btn-submit:hover {
    transform: translateY(-3px);
    box-shadow: 0 6px 25px rgba(255, 107, 107, 0.6);
}

/* Footer */
.footer {
    background: #222;
    color: white;
    text-align: center;
    padding: 2rem 0;
}
.btn_flotante {
  position: fixed;
  bottom: 20px;
  right: 20px;
}

.btn_flotante a {
  display: inline-block; 
  background-color:#ffffff ;
  color:white;
  padding: 12px 12px;
  border-radius: 50px;
  text-decoration: none;
  box-shadow: 0px 4px 6px rgba(0, 0, 0, 0.4);
  transition: background-color 0.3s, transform 0.3s;
}
.btn_flotante a:hover {
  background-color: #22BE2F;
  transform: translateY(-30px);
}
 .btn_flotante a img{ 
    width: 55px;
    height: 55px;
    vertical-align: middle;


}


/* Animations */
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(50px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes float {
    0%, 100% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-20px);
    }
}

/* RESPONSIVE STYLES */

/* Large Tablets and Small Desktops */
@media (max-width: 1024px) {
    .container {
        padding: 0 1.5rem;
    }

    .nav {
        padding: 0 1.5rem;
    }

    .hero h1 {
        font-size: 3rem;
    }

    .hero p {
        font-size: 1.2rem;
    }

    .products-grid {
        grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
        gap: 1.5rem;
    }

    .section-title {
        font-size: 2.2rem;
    }

    .about-content {
        gap: 2rem;
    }

    .about-text h2 {
        font-size: 2.2rem;
    }
}

/* Tablets */
@media (max-width: 768px) {
    .nav-links {
        display: none;
    }

    .mobile-menu-btn {
        display: flex;
    }

    .hero {
        padding: 0 1rem;
    }

    .hero h1 {
        font-size: 2.5rem;
        margin-bottom: 1.5rem;
    }

    .hero p {
        font-size: 1.1rem;
        margin-bottom: 2.5rem;
    }

    .hero-content {
        padding: 0 1rem;
    }

    .container {
        padding: 0 1rem;
    }

    .section-title {
        font-size: 2rem;
        margin-bottom: 2rem;
    }

    .products {
        padding: 4rem 0;
    }

    .products-grid {
        grid-template-columns: 1fr;
        gap: 1.5rem;
    }

    .product-card {
        padding: 1.5rem;
    }

    .about {
        padding: 4rem 0;
    }

    .about-content {
        grid-template-columns: 1fr;
        text-align: center;
        gap: 2rem;
    }

    .about-text h2 {
        font-size: 2rem;
    }

    .about-image {
        height: 250px;
        order: -1;
    }

    .contact {
        padding: 4rem 0;
    }

    .contact h2 {
        font-size: 2rem;
    }

    .form-row {
        grid-template-columns: 1fr;
    }

    .contact-form {
        padding: 0 1rem;
    }

    .floating-circle {
        display: none;
    }

    .btn {
        padding: 0.8rem 1.5rem;
        font-size: 0.9rem;
    }
}

/* Mobile Phones */
@media (max-width: 480px) {
    .nav {
        padding: 0 1rem;
    }

    .logo {
        font-size: 1.5rem;
    }

    .hero {
        height: 90vh;
        padding: 0 0.5rem;
    }

    .hero h1 {
        font-size: 2rem;
        line-height: 1.2;
    }

    .hero p {
        font-size: 1rem;
        margin-bottom: 2rem;
    }

    .sesion{
    color: #fff !important;
    background: linear-gradient(9deg,rgba(2, 0, 36, 1) 0%, rgba(169, 6, 184, 1) 35%, rgba(122, 162, 255, 1) 100%);
    
    padding: 15px;
    border-radius: 25px;
}

    .section-title {
        font-size: 1.8rem;
    }

    .products-grid {
        gap: 1rem;
    }

    .product-card {
        padding: 1.2rem;
        margin: 0 0.5rem;
    }

    .product-icon {
        width: 60px;
        height: 60px;
        font-size: 1.5rem;
    }

    .product-card h3 {
        font-size: 1.3rem;
    }

    .price {
        font-size: 1.5rem;
    }

    .about-text h2 {
        font-size: 1.8rem;
    }

    .about-text p {
        font-size: 1rem;
    }

    .about-image {
        height: 200px;
        font-size: 3rem;
    }

    .contact h2 {
        font-size: .8rem;
    }

    .contact p {
        font-size: 1rem;
        padding: 0 1rem;
    }

    .contact-form {
        padding: 0 0.5rem;
    }

    input, textarea {
        padding: 0.8rem;
        font-size: 0.9rem;
    }

    .btn-submit {
        padding: 0.8rem 1.5rem;
        font-size: 1rem;
    }

    .btn {
        padding: 0.7rem 1.2rem;
        font-size: 0.85rem;
    }
}

/* Extra Small Mobile */
@media (max-width: 320px) {
    .hero h1 {
        font-size: 1.8rem;
    }

    .hero p {
        font-size: 0.9rem;
    }

    .section-title {
        font-size: 1.6rem;
    }

    .product-card {
        padding: 1rem;
    }

    .about-image {
        height: 150px;
        font-size: 2.5rem;
    }

    .contact-form {
        gap: 1rem;
    }

    input, textarea {
        padding: 0.7rem;
    }
}

/* Landscape Mobile */
@media (max-height: 500px) and (orientation: landscape) {
    .hero {
        height: 100vh;
        padding-top: 60px;
    }

    .hero h1 {
        font-size: 2rem;
        margin-bottom: 0.5rem;
    }

    .hero p {
        font-size: 1rem;
        margin-bottom: 1rem;
    }

    .hero-content {
        padding: 1rem;
    }
}
