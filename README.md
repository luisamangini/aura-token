# AURA Token

## 1. Visão Geral

O **AURA Token (AURA)** é um **utility token ERC-20** criado para uma comunidade de descoberta e curadoria musical.

A proposta do projeto é incentivar usuários a compartilhar músicas de forma criativa, ajudando outras pessoas a descobrir novos estilos, artistas e contextos musicais.

A plataforma recompensa contribuições como:

* compartilhamento de músicas pouco conhecidas;
* recomendação de músicas de estilos diferentes;
* publicação de uma música acompanhada de uma foto que represente seu mood;
* associação entre músicas e sentimentos ou situações específicas;
* criação de seleções musicais temáticas;
* participação frequente na comunidade.

O objetivo é transformar a descoberta e o compartilhamento de músicas em uma experiência mais divertida, social e gamificada.

---

## 2. Problema e Proposta de Valor

Grande parte da descoberta musical atualmente depende de algoritmos e rankings de popularidade.

O AURA propõe uma alternativa baseada na **curadoria humana**, recompensando usuários que contribuem com recomendações criativas e relevantes para a comunidade.

Assim, o token busca incentivar comportamentos que geram valor para o ecossistema e tornar o compartilhamento de músicas um hábito recorrente.

---

## 3. Tipo do Token

O AURA é classificado como um **utility token**.

Sua principal função é recompensar usuários por suas contribuições e permitir o uso do token dentro do ecossistema da plataforma.

Ele não foi criado para manter um valor fixo, como uma **stablecoin**, nem possui como função principal dar poder de governança aos usuários, como um **governance token**.

---

## 4. Parâmetros do Token

| Parâmetro                | Definição                                                             |
| ------------------------ | --------------------------------------------------------------------- |
| **Nome**                 | AURA Token                                                            |
| **Símbolo**              | AURA                                                                  |
| **Padrão**               | ERC-20                                                                |
| **Blockchain**           | Ethereum                                                              |
| **Rede utilizada**       | Sepolia Testnet                                                       |
| **Supply inicial**       | 1.000.000 AURA                                                        |
| **Total Supply inicial** | 1.000.000 AURA                                                        |
| **Max Supply**           | Não definido                                                          |
| **Divisibilidade**       | 18 casas decimais                                                     |
| **Minting**              | Permitido                                                             |
| **Permissão de Minting** | Apenas o proprietário (`owner`)                                       |
| **Burn**                 | Não implementado                                                      |
| **Mecanismo de emissão** | Novos tokens podem ser emitidos pelo `owner` através da função `mint` |

O AURA utiliza um modelo de **supply dinâmico**.

No momento do deploy, são criados **1.000.000 AURA**. Como o contrato permite a emissão de novos tokens, o `totalSupply` pode aumentar ao longo do tempo e não existe um `maxSupply` definido.

Essa escolha está relacionada ao funcionamento do AURA como sistema de recompensas. Como novas contribuições podem continuar sendo realizadas pelos usuários, a plataforma pode precisar emitir novos tokens para recompensar essas atividades.

---

## 5. Circulação e Permissões

Os tokens AURA podem ser transferidos entre carteiras compatíveis com a rede Ethereum.

O fluxo previsto é:

> **Usuário contribui com a comunidade → contribuição é validada → usuário recebe AURA → tokens ficam disponíveis em sua carteira → usuário pode manter ou transferir os tokens.**

A criação de novos tokens é restrita ao proprietário do contrato, garantindo que usuários comuns não possam emitir AURA livremente.

As transferências entre usuários seguem o comportamento padrão do ERC-20.

---

## 6. Smart Contract

O contrato foi desenvolvido em **Solidity**, utilizando implementações da biblioteca **OpenZeppelin** para o padrão ERC-20 e para controle de propriedade.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract AuraToken is ERC20, Ownable {

    constructor() ERC20("AURA Token", "AURA") Ownable(msg.sender) {
        _mint(msg.sender, 1_000_000 * 10 ** decimals());
    }

    function mint(address to, uint256 amount) public onlyOwner {
        _mint(to, amount * 10 ** decimals());
    }
}
```

### Funcionamento do contrato

O construtor define o nome e o símbolo do token e cria inicialmente **1.000.000 AURA** para a carteira responsável pelo deploy.

A função `mint` permite a criação de novos tokens, mas possui o modificador `onlyOwner`, o que significa que apenas o proprietário do contrato pode realizar essa ação.

As funções padrão do ERC-20 são herdadas da implementação da OpenZeppelin, incluindo:

* `transfer()` — transferência de tokens;
* `balanceOf()` — consulta de saldo;
* `totalSupply()` — consulta da quantidade total de tokens;
* `approve()` — autorização de uso de tokens;
* `allowance()` — consulta de autorização;
* `transferFrom()` — transferência utilizando uma autorização previamente concedida.

---

## 7. Deploy

O contrato foi compilado e implantado utilizando o **Remix IDE**, com a **MetaMask** conectada à rede de testes **Sepolia**.

### Endereço do contrato

```text
0xd132C13153A6c3c7091715D02D48954b734C0870
```

Após o deploy, o supply inicial de **1.000.000 AURA** foi atribuído à carteira responsável pela implantação do contrato.

---

## 8. Teste de Transferência

Para validar o funcionamento do token, foi realizada uma transferência entre duas contas MetaMask.

### Quantidade transferida

**10 AURA**

A transferência foi realizada da carteira responsável pelo deploy para uma segunda carteira.

Como o token utiliza **18 casas decimais**, o valor informado ao contrato na função `transfer` foi:

```text
10000000000000000000
```

A transação foi confirmada com sucesso na rede **Sepolia** e registrada no **Sepolia Etherscan**.

### Hash da transação

```text
0x9ef2e4b961bd578f4dcd7af56495f89238141aeab399373b22506ce7bda12cf0
```

---

## 9. Tecnologias Utilizadas

* **Solidity**
* **Ethereum**
* **ERC-20**
* **OpenZeppelin**
* **Remix IDE**
* **MetaMask**
* **Sepolia Testnet**
* **Sepolia Etherscan**

---

## 10. Relação com o Ecossistema

O AURA funciona como o elemento de recompensa e incentivo dentro da comunidade musical.

Os usuários recebem tokens ao realizar contribuições que geram valor para a plataforma, como:

* descobrir músicas pouco conhecidas;
* criar associações entre músicas e moods;
* produzir seleções temáticas;
* compartilhar músicas de estilos diferentes;
* participar de desafios;
* manter uma participação frequente na comunidade.

Dentro do ecossistema, os tokens poderão ser utilizados para acessar funcionalidades e benefícios, como:

* destacar recomendações;
* desbloquear recursos especiais;
* personalizar o perfil;
* participar de experiências e desafios da comunidade;
* acessar funcionalidades exclusivas.

Dessa forma, o AURA cria um ciclo de incentivo:

> **Contribuir → receber AURA → utilizar AURA no ecossistema → continuar participando da comunidade.**

---

## 11. Possíveis Evoluções

Em versões futuras, o AURA poderia ser integrado a uma aplicação completa de descoberta musical.

A plataforma poderia incluir:

* sistema de moods;
* publicação de músicas com imagens;
* rankings de curadores;
* desafios musicais;
* streaks de participação;
* avaliações da comunidade;
* diferentes recompensas de acordo com a qualidade das contribuições;
* integração com plataformas de streaming de música.

Nesta primeira versão, o projeto concentra-se na **criação, emissão e transferência do token ERC-20 na blockchain Ethereum**, utilizando a rede de testes Sepolia.
