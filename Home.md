Welcome to the CanToSerial.X wiki!
## Note iniziali: 
La seriale è impostata per una trasmissione a 9600baud, impostando SPBRGH = 103 si ottiene un baud di 9615, quindi l'errore sulla trasmissione è del 0.16%. Il can bus per ora è impostato a 125kHz ma verrà in futuro velocizzato fino a 500kHz (BRP = 0).
# Funzionamento di base:
## Conversione Seriale -> Can Bus 
Il programma attende l'invio di un array (ovviamente unsigned char per specifiche della seriale) di 11 byte. Il primo byte ricevuto servirà al pic per capire se deve mandare un data frame o un remote frame. I successivi due byte contengono l'id (MSB sul secondo byte arrivato). I restanti contengono i dati da mandare in ordine crescente.

## Conversione Can Bus -> Serial 
Vale quanto scritto prima ma al contrario.