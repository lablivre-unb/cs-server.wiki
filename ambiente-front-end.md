# Configuração ambiente frontend

A configuração do ambiente de frontend é bem mais simples que a do backend. Bastando
ter o node instalado na maquina.

**Instalando o nodejs**
Pegue um pacote para a sua distribuição, em que a versão do nodejs seja >= 7:
[install node](https://nodejs.org/en/download/package-manager)

**Instalando o yarn(opcional)**
Recomendamos fortemente o uso do yarn no lugar do npm:
[install yarn](https://yarnpkg.com/lang/en/docs/install)

**Instalando pacotes**
Basta executar

```bash
yarn install
```

ou

```bash
npm install
```

**Para iniciar os ambiente de dev e prod**
DEV
```
yarn dev
```

PROD
```
yarn build
```