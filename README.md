# RobotFinance

Simulacion local de la administracion financiera de un brazo robotico: servicios,
ingresos, inventario, compra autonoma de materiales y certificacion NFT.

## Flujo demostrado

1. El cliente paga RBT al robot.
2. El robot registra el ingreso y crea el servicio.
3. El contrato evalua el stock y el patrimonio.
4. El robot autoriza y ejecuta la compra necesaria.
5. `RobotFinance` transfiere RBT reales de la wallet del robot al proveedor,
   usando la aprobacion ERC-20 previa.
6. Se registran gasto, movimiento financiero e inventario actualizado.
7. El servicio se finaliza y el cliente recibe su NFT.

## Ejecutar en local

En una primera terminal:

```powershell
npx.cmd hardhat node
```

En una segunda terminal:

```powershell
npx.cmd hardhat run scripts/deploy.ts --network localhost
npx.cmd hardhat run scripts/simulation.ts --network localhost
```

Cada despliegue actualiza `deployments.json`. Debe redeplegarse antes de ejecutar
la simulacion cuando cambien los contratos o se reinicie el nodo local.

## Verificacion automatizada

```powershell
npm.cmd test
```

La prueba cubre compra exitosa, inventario suficiente, material inexistente,
fondos insuficientes y asociacion/propiedad del NFT.
