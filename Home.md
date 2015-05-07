# Apresentação 

## Classes

1. Arena
1. Tanque
1. Missil 
1. Colisão

### Tanque 

Desenho, X, Y, DirecaoX, DirecaoY, angulo, raio, velocidade, estaAtivo, podeAtirar, destruido

### Missil 
Desenho, X, Y, DirecaoX, DirecaoY, angulo, raio, velocidade, visivel


X, Y, DirecaoX, DirecaoY, angulo, 
### Arena 


## Principios de Funcionamento

### Tiro 

É feita uma verificação constante do conteúdo da lista de mísseis nos tanques e caso encontre move-o até ele sair da arena.

### Colisão 

1. Soma dos raios das duas circunferências 
1. Valor da Hipotenusa, ou distância entre os raios

se a soma dos raios for menor que a hipotenusa houve colisão

### Desempenho 

ExecutorService pool;
pool.execute(new Thread());

### Movimento 

Frente
Direção de x = x + sen(angulo)
Direção de y = y - cos(angulo)


### Velocidade

velocidade + x e velocidade + y


### Tiro 

a Classe Tanque possui um Hashset de Misseis que é alimentado a cada disparo e removido no termino do tiro;




 


