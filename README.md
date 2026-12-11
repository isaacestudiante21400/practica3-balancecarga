# Práctica 3: Balanceo de carga con Nginx en Docker

## 1. Comprobación de sintaxis en rundash-web-1 (`nginx -t`)

![nginx -t en rundash-web-1](capturas/1.png)

## 2. Comprobación de sintaxis en rundash-web-2 (`nginx -t`)

![nginx -t en rundash-web-2](capturas/1b.png)

## 3. Comprobación de sintaxis en rundash-lb (`nginx -t`)

![nginx -t en rundash-lb](capturas/1c.png)

## 4. Reparto round-robin

![Reparto round-robin](capturas/2.png)

## 5. Tolerancia a fallos

![Tolerancia a fallos](capturas/3.png)

## 6. Aislamiento de los backends (`docker port`)

![docker port](capturas/4.png)
