import url('https://fonts.googleapis.com/css2?family=Anuphan:wght@100&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@300&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Darker+Grotesque:wght@300&family=Quicksand:wght@300&display=swap');


*{ margin: 0;
    padding: 0;
    text-decoration: none;
}
 


.transparente {
    background-color: #000000;
    top: 17%;
    left: 50%;
    height: 65%;
    width: 27%;
    opacity: 0.9;
    position: absolute;
    border-radius: 10px;
    -webkit-filter: drop-shadow(20px 10px 5px rgba(0,0,0,.5));
    filter: drop-shadow(20px 15px 5px rgba(0,0,0,.5));
}

.transparente2 {
    background-color: #5b127c;
    top: 17%;
    left: 20.3%;
    height: 65%;
    width: 30%;
    position: absolute;
    border-radius: 14px 0px 0px 15px;
    -webkit-filter: drop-shadow(20px 10px 5px rgba(0,0,0,.5));
    filter: drop-shadow(20px 15px 5px rgba(0,0,0,.5));
}

.fundo {    
    height: 100vh;
    width: 100vw;
    position: absolute;
}

.fundo-roxin {
    top: 17%;
    left: 20%;
    height: 65%;
    width: 30%;
    position: absolute;
    border-radius: 5px;
    z-index: 3000;
    opacity: 0.3;
}

.return {
    top: 43%;
    left: 0%;
    height: 10%;
    width: 3%;
    background-color: #5b127c;
    border-radius: 0px 60px 60px 0px;
    position: absolute;
    transition: all 0.5s;
}

.return:hover {
    background-color: #c13cff;
    -webkit-transform: scale(1.05);
    transform: scale(1.05);
    -webkit-filter: drop-shadow(20px 10px 5px rgba(0,0,0,.5));
    filter: drop-shadow(20px 15px 5px rgba(0,0,0,.5));
    opacity: 0.9;
}

.seta-return {
    top: 8%;
    left: -20%;
    height: 80%;
    width: 110%;
    position: absolute;
    z-index: 90000;
}

.titulo-login {
    color: aliceblue;
    top: 15%;
    left: 43%;
    height: 65%;
    width: 25%;
    position: absolute;
    font-family: 'Anuphan', sans-serif;
    font-weight: bold;
    font-size: 40px;
    z-index: 100;

}

.email {
    background-color: #5e5e5e;
    top: 35%;
    left: 15%;
    height: 7%;
    width: 70%;
    opacity: 0.6;
    position: absolute;
    z-index: 200;
    border-radius: 30px;
    cursor: text;
}

.senha {
    background-color: #5e5e5e;
    top: 50%;
    left: 15%;
    height: 7%;
    width: 70%;
    opacity: 0.6;
    position: absolute;
    z-index: 200;
    border-radius: 30px;
    cursor: text;
}

.entrar {
    background-color: #5b127c;
    top: 70%;
    left: 15%;
    height: 7%;
    width: 70%;
    opacity: 0.8;
    position: absolute;
    z-index: 200;
    border-radius: 30px;
    transition: all 0.5s;

}

.entrar:hover {
    background-color: #c13cff;
    -webkit-transform: scale(1.05);
    transform: scale(1.05);
    -webkit-filter: drop-shadow(20px 10px 5px rgba(0,0,0,.5));
    filter: drop-shadow(20px 15px 5px rgba(0,0,0,.5));
    opacity: 0.9;
}


.email-text {
    font-size: 15px;
    color: aliceblue;
    top: 30%;
    left: 8%;
    height: 65%;
    width: 25%;
    position: absolute;
    font-family: 'Anuphan', sans-serif;
    font-weight: bold;
}

.senha-text {
    font-size: 15px;
    color: aliceblue;
    top: 30%;
    left: 8%;
    height: 65%;
    width: 25%;
    position: absolute;
    font-family: 'Anuphan', sans-serif;
    font-weight: bold;   
}

.entrar-text {
    font-size: 17px;
    color: rgb(255, 255, 255);
    top: 25%;
    left: 45%;
    height: 65%;
    width: 25%;
    position: absolute;
    font-family: 'Anuphan', sans-serif;
    font-weight: bold;   
    cursor: pointer;
    transition: all 0.5s;
}

.entrar-text {
    -webkit-transform: scale(1.05);
    transform: scale(1.05);
    -webkit-filter: drop-shadow(20px 10px 5px rgba(0,0,0,.5));
    filter: drop-shadow(20px 15px 5px rgba(0,0,0,.5));
}

.titulo-welcome {
    font-size: 47px;
    color: aliceblue;
    top: 30%;
    left: 13%;
    height: 65%;
    width: 85%;
    position: absolute;
    font-family: 'Quicksand', sans-serif;
    font-weight: bold;
    -webkit-filter: drop-shadow(20px 10px 5px rgba(0,0,0,.5));
    filter: drop-shadow(20px 15px 5px rgba(0,0,0,.5));
}

.corpo-welcome {
    font-size: 33px;
    color: aliceblue;
    top: 40%;
    left: 17%;
    height: 65%;
    width: 70%;
    position: absolute;
    font-family: 'Darker Grotesque', sans-serif;
    -webkit-filter: drop-shadow(20px 10px 5px rgba(0,0,0,.5));
    filter: drop-shadow(20px 15px 5px rgba(0,0,0,.5));
}

