*{
    margin: 0;
    padding: 0;
  }
  

body {
    background: linear-gradient(90.13deg, #191F76 16.62%, #AE3F96 160.61%);

 }

 /* menu */

.cabecalho-menu li a {
 text-decoration: none;
}

.cabecalho-menu ul{
    list-style: none;/* tirar os pontinhos */
    position: absolute;/* para usar z-index fixed ou absolute*/
    
}

.cabecalho-menu a {
    color: aliceblue;
}

.cabecalho-menu a:hover {
    color:  #8759f5;
    transform: matrix(4);
    transform: scale(1.1);
    transition: all 0.5s;
}


.cabecalho-menu{
    width: 100%;
    height: 80px;
    background-color: linear-gradient(98.13deg, #8a002c 16.62%, #9701274d 130.61%);
    font-family: arial; /* formatar cor de fundo largura altura cor da letra e tipo de letra do menu*/

 
}
.cabecalho-menu  li a{
    padding: 25px;
    display: block;
    text-decoration: none;/* tira  a linha do link*/
    text-align: center;/* alinha no centro do bloco*/
    color:aliceblue;
      
} /* formatar o bloco do link no menu*/
 


.Home {
    font-size: 100%;
    top: 10px;
    left: 30px;
    font-family: 'Anuphan', sans-serif;
    position: absolute;
    
    
}

.Explorar{
    font-size: 100%;
    top: 10px;
    left: 130px;
    font-family: 'Anuphan', sans-serif;
    position: absolute;
    
}

.Beats {
    font-size: 100%;
    top: 10px;
    left: 230px;
    font-family: 'Anuphan', sans-serif;
    position: absolute;
    
}

.Top10 {
    font-size: 100%;
    top: 10px;
    left: 320px;
    font-family: 'Anuphan', sans-serif;
    position: absolute;
    
}

.barra-search-opacity {
    width: 420px;
    height: 33px;
    top: 33px;
    left: 1400px;
    border-radius: 15px;
    opacity: 0.6;
    filter: alpha(opacity=40);
    position: absolute;
}

.lupa-search {
    width: 35px;
    height: 25px;
    top: 37px;
    left: 1405px;
    border-radius: 15px;
    opacity: 0.6;
    filter: alpha(opacity=40);
    position: absolute;
}

.text-procura {
    color: aliceblue;
    font-family: 'Anuphan', sans-serif;
    font-size: 15px;
    top: 40px;
    left: 1450px;
    position: absolute;
    opacity: 0.5;
    filter: alpha(opacity=40);
}

 /* fim menu */


.play-index {
    width: 220px;
    height: 220px;
    top: 280px;
    left: 810px;
    position: absolute;
    opacity: 0.9;
    filter: alpha(opacity=40);
    transition: all 0.9s;
}

.play-index:hover {
    -webkit-transform: scale(1.10);
    transform: scale(1.06);
}

.text-colab {
    color: aliceblue;
    font-family: 'Anuphan', sans-serif;
    font-size: 25px;
    top: 520px;
    left: 600px;
    position: absolute;
    opacity: 0.4;
    filter: alpha(opacity=40);
}

.butt-listen {
    background-color: #3D0961;
    width: 240px;
    height: 80px;
    top: 620px;
    left: 650px;
    position: absolute;
    border-radius: 3%;
    transition: all 0.9s;
    cursor: pointer;
}

.butt-listen:hover {
    -webkit-transform: scale(1.10);
    transform: scale(1.06);
}


.butt-pub {
    background-color: #59176D;
    width: 240px;
    height: 80px;
    top: 620px;
    left: 970px;
    position: absolute;
    border-radius: 3%;
    transition: all 0.9s;
    cursor: pointer;
}

.butt-pub:hover {
    -webkit-transform: scale(1.10);
    transform: scale(1.06);
}


.text-ouvir-beats {
    font-size: 19px;
    top: 25px;
    left: 62px;
    color: aliceblue;
    font-family: 'Anuphan', sans-serif;
    font-weight: bold;
    opacity: 0.7;
    filter: alpha(opacity=40);
    position: absolute;
    cursor: pointer;
}


.text-publicar-beats {
    font-size: 19px;
    top: 25px;
    left: 50px;
    color: aliceblue;
    font-family: 'Anuphan', sans-serif;
    font-weight: bold;
    opacity: 0.7;
    filter: alpha(opacity=40);
    position: absolute;
    cursor: pointer;
}

section{
    position: relative;
    width: 100%;
    height: 100vh;
    background: linear-gradient(90.13deg, #191F76 16.62%, #AE3F96 160.61%);
    overflow: hidden;
    z-index: -200;
    opacity: 0.4;
    filter: alpha(opacity=40);
  }

  section .air{
    position: absolute;
    bottom: 0;
    top: 780px;
    left: 0;
    width: 100%;
    height: 100px;
    background: url(https://1.bp.blogspot.com/-xQUc-TovqDk/XdxogmMqIRI/AAAAAAAACvI/AizpnE509UMGBcTiLJ58BC6iViPYGYQfQCLcBGAsYHQ/s1600/wave.png);
    background-size: 1000px 100px
  }

  section .air.air1{
    animation: wave 30s linear infinite;
    z-index: 1000;
    opacity: 1;
    animation-delay: 0s;
    bottom: 0;
  }

  section .air.air2{
    animation: wave2 15s linear infinite;
    z-index: 999;
    opacity: 0.5;
    animation-delay: -5s;
    bottom: 10px;
  }

  section .air.air3{
    animation: wave 30s linear infinite;
    z-index: 998;
    opacity: 0.2;
    animation-delay: -2s;
    bottom: 15px;
  }
  
  section .air.air4{
    animation: wave2 5s linear infinite;
    z-index: 997;
    opacity: 0.7;
    animation-delay: -5s;
    bottom: 20px;
  }
  @keyframes wave{
    0%{
      background-position-x: 0px; 
    }
    100%{
      background-position-x: 1000px; 
    }
  }
  @keyframes wave2{
    0%{
      background-position-x: 0px; 
    }
    100%{
      background-position-x: -1000px; 
    }
  }