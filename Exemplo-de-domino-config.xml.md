	<?xml version="1.0" encoding="UTF-8"?>
    <domino>
	  <duplas>
	    <dupla> 
          <jogador nome="Amanda" classe="com.github.abdonia.domino.exemplos.JogadorMamao"/>
          <jogador nome="Bruno" classe="com.github.abdonia.domino.exemplos.JogadorQueNaoGostaDeCarroca"/>
        </dupla>
        <dupla>
          <jogador nome="Igor" classe="com.github.abdonia.domino.exemplos.JogadorAlheio"/>
          <jogador nome="Ronaldo" classe="com.github.abdonia.domino.exemplos.JogadorMamao"/>
        </dupla>
      </duplas>
	  
      <event-listeners>
        <!-- Imprime no console tudo o que acontece no jogo -->
        <event-listener classe="com.github.abdonia.domino.log.LoggerDominoEventListener"/>
      </event-listeners>
    </domino>