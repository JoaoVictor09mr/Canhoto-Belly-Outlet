
Loja Belly & JV

A Loja Canhoto & Belly nasceu com a proposta de unir beleza, praticidade e tecnologia em um único espaço. Criada como um projeto de desenvolvimento web, a loja foi pensada para proporcionar aos clientes uma experiência de compra simples, organizada e agradável, desde o cadastro até a escolha dos produtos e a finalização da compra.

A Loja Belly & JV foi desenvolvida como um projeto acadêmico com o objetivo de criar uma experiência de compra online simples e funcional. O site foi construído utilizando PHP, HTML e CSS, com integração ao MySQL para o armazenamento dos dados dos clientes e das vendas. A proposta é simular o funcionamento de uma loja virtual, desde o cadastro do usuário e escolha dos produtos até a confirmação e registro da compra.

Tudo Do Nosso Site <3

. Visualização dos produtos disponíveis na loja e seus respectivos preços

. Sistema de cadastro dividido em duas etapas, com informações pessoais e criação de login e senha

. Área de login, permitindo a autenticação dos usuários cadastrados

. Carrinho de compras, onde é possível adicionar e retirar produtos

. Processo de finalização, com seleção da forma de pagamento e confirmação do pedido

. Armazenamento das vendas realizadas diretamente no banco de dados MySQL

. Restrição de compra para usuários não autenticados, direcionando o cliente ao login antes de prosseguir com o pedido

//Estrutura De Banco De Dados em SQL

O banco de dados utilizado no projeto foi desenvolvido em MySQL.
📄 [Visualizar código do banco de dados](jv.sql)


Aqui O Script Para A Criação Do Banco no PHP My Admin.
### Código SQL

```sql
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Banco de dados: `jv`
--

-- --------------------------------------------------------

--
-- Estrutura para tabela `usuarios`
--

CREATE TABLE `usuarios` (
  `id` int(11) NOT NULL,
  `nome` varchar(100) NOT NULL,
  `cpf` varchar(20) NOT NULL,
  `endereco` varchar(150) NOT NULL,
  `bairro` varchar(100) NOT NULL,
  `cidade` varchar(100) NOT NULL,
  `estado` varchar(50) NOT NULL,
  `cep` varchar(20) NOT NULL,
  `login` varchar(100) DEFAULT NULL,
  `senha` varchar(255) DEFAULT NULL,
  `email_verificado` tinyint(1) NOT NULL DEFAULT 0,
  `codigo_verificacao` varchar(64) DEFAULT NULL,
  `codigo_expira` datetime DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

--
-- Despejando dados para a tabela `usuarios`
--

INSERT INTO `usuarios` (`id`, `nome`, `cpf`, `endereco`, `bairro`, `cidade`, `estado`, `cep`, `login`, `senha`, `email_verificado`, `codigo_verificacao`, `codigo_expira`) VALUES
(1, 'jv', '222222222222', '2222222222', '2222222222', '222222222', '222222222222', '22222222222', 'jvmr527@gmail.com', 'b59c67bf196a4758191e42f76670ceba', 0, NULL, NULL),
(2, 'maria', '33213', '232123', '123213', '1232123', '232132', '23212321', 'maria@4432342', '96e79218965eb72c92a549dd5a330112', 0, NULL, NULL),
(3, 'Isabelly', '08072459503', 'Jardim América 1', 'Jardim América', 'Eunápolis', 'Bahia', '45821455', 'isabelly2026@gmail.com', '7fca083b9cc1e3c182b0eeb6ee6d6b71', 0, NULL, NULL),
(4, 'jv', '1002303021', 'rua centro', 'centro', 'eunapolis ', 'ba', '458302102', 'jv@gmail.com', 'b59c67bf196a4758191e42f76670ceba', 0, NULL, NULL),
(5, 'joao', '44343543', '23423423', '234323432', '3442432', '34243234', '433423432', NULL, NULL, 0, NULL, NULL);

-- --------------------------------------------------------

--
-- Estrutura para tabela `vendas`
--

CREATE TABLE `vendas` (
  `Id` int(11) NOT NULL,
  `NumeroVenda` varchar(30) NOT NULL,
  `Usuario` varchar(100) NOT NULL,
  `DataHora` varchar(30) NOT NULL,
  `Produto` varchar(100) NOT NULL,
  `Valor` decimal(10,2) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

--
-- Despejando dados para a tabela `vendas`
--

INSERT INTO `vendas` (`Id`, `NumeroVenda`, `Usuario`, `DataHora`, `Produto`, `Valor`) VALUES
(1, '20260919015432', 'jvmr527@gmail.com', '2026-09-19 01:54:32', 'Jaqueta Branca', 159.90),
(2, '20260919020416', 'maria@4432342', '2026-09-19 02:04:16', 'Camiseta Preta', 49.90),
(3, '20260919023614', 'maria@4432342', '2026-09-19 02:36:14', 'Camisa Manga Curta', 89.90),
(4, '20260921145029', 'isabelly2026@gmail.com', '2026-09-21 14:50:29', 'Camiseta Preta', 49.90),
(5, '20260921153504', 'isabelly2026@gmail.com', '2026-09-21 15:35:04', 'Camiseta Preta', 49.90),
(6, '20260921153504', 'isabelly2026@gmail.com', '2026-09-21 15:35:04', 'Jaqueta Branca', 159.90),
(7, '20260921154410', 'isabelly2026@gmail.com', '2026-09-21 15:44:10', 'Camiseta Branca', 49.90),
(8, '20261122183925', 'jv@gmail.com', '2026-11-22 18:39:25', '', 0.00),
(9, '20261122184208', 'jv@gmail.com', '2026-11-22 18:42:08', 'Camisa Manga Curta', 89.90),
(10, '20261122184220', 'jv@gmail.com', '2026-11-22 18:42:20', 'Camisa Manga Curta', 89.90),
(11, '20261122190519993', 'jvmr527@gmail.com', '2026-11-22 19:05:19', 'Camisa Manga Curta', 89.90),
(12, '20261122191417370', 'jvmr527@gmail.com', '2026-11-22 19:14:17', 'Jaqueta Branca', 159.90),
(13, '20261122192814680', 'jvmr527@gmail.com', '2026-11-22 19:28:14', 'Camiseta Branca', 49.90),
(14, '20261122193346464', 'jvmr527@gmail.com', '2026-11-22 19:33:46', 'Camisa Manga Curta', 89.90);

--
-- Índices para tabelas despejadas
--

--
-- Índices de tabela `usuarios`
--
ALTER TABLE `usuarios`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `cpf` (`cpf`),
  ADD UNIQUE KEY `login` (`login`);

--
-- Índices de tabela `vendas`
--
ALTER TABLE `vendas`
  ADD PRIMARY KEY (`Id`);

--
-- AUTO_INCREMENT para tabelas despejadas
--

--
-- AUTO_INCREMENT de tabela `usuarios`
--
ALTER TABLE `usuarios`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=6;

--
-- AUTO_INCREMENT de tabela `vendas`
--
ALTER TABLE `vendas`
  MODIFY `Id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=15;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

```
MAPA CONCEITUAL // BANCO DE DADOS
<img width="1137" height="642" alt="Image" src="https://github.com/user-attachments/assets/f0339367-52b1-4f8c-bb31-f1eb2bae1bb0" />


MAPA LÓGICO // BANCO DE DADOS
<img width="1145" height="641" alt="Image" src="https://github.com/user-attachments/assets/d8d11e80-1a52-40b2-b030-856790f78b1a" />



ATENÇÃO, para funcionar corretamente, precisa criar uma pasta no XAMPP, não no htdocs, com o nome de config e adicionar o smtp.php
