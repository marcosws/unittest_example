# Exemplo de Projeto com Unittest em Python

Este é um projeto de exemplo que demonstra como usar o framework de testes unitários `unittest` em Python. O projeto inclui uma classe simples de calculadora com operações básicas e seus respectivos testes.

## Estrutura do Projeto

```
unittest_example/
│
├── calculator.py      # Classe principal com operações matemáticas
├── test_calculator.py # Testes unitários
└── __init__.py       # Arquivo que marca o diretório como pacote Python
```

## Configuração do Ambiente

### 1. Criar e Ativar o Ambiente Virtual

```bash
# Criar um novo diretório para o projeto
mkdir unittest_example
cd unittest_example

# Criar o ambiente virtual
python -m venv .venv

# Ativar o ambiente virtual
# No Linux/macOS:
source .venv/bin/activate
# No Windows:
# .venv\Scripts\activate
```

Quando o ambiente virtual está ativado, você verá o nome do ambiente `(.venv)` no início do seu prompt de comando.

## Executando os Testes

Para executar os testes, você pode usar o seguinte comando:

```bash
python -m unittest test_calculator.py -v
```

O parâmetro `-v` ativa o modo verbose, que mostra detalhes sobre cada teste executado.

## Estrutura dos Testes

O arquivo `test_calculator.py` contém uma classe de teste `TestCalculator` que herda de `unittest.TestCase`. Cada método de teste segue estas convenções:

1. Nome do método começa com `test_`
2. Utiliza métodos de asserção como `assertEqual`, `assertRaises`
3. Inclui docstring explicando o propósito do teste
4. Testa diferentes cenários (números positivos, negativos, zero)

### Exemplo de Método de Teste

```python
def test_add(self):
    """Test addition of two numbers"""
    self.assertEqual(self.calc.add(4, 7), 11)
    self.assertEqual(self.calc.add(-1, 1), 0)
    self.assertEqual(self.calc.add(-1, -1), -2)
```

## Funcionalidades da Calculadora

A classe `Calculator` implementa as seguintes operações:

- `add(x, y)`: Soma dois números
- `subtract(x, y)`: Subtrai y de x
- `multiply(x, y)`: Multiplica dois números
- `divide(x, y)`: Divide x por y (inclui verificação de divisão por zero)

## Boas Práticas Implementadas

1. **Setup do Teste**: Uso do método `setUp` para inicializar objetos necessários antes de cada teste
2. **Docstrings**: Documentação clara para cada método e teste
3. **Tratamento de Exceções**: Teste específico para verificar o comportamento em caso de erro (divisão por zero)
4. **Organização**: Separação clara entre código de produção e código de teste

## Como Adicionar Novos Testes

Para adicionar novos testes:

1. Crie um novo método na classe `TestCalculator`
2. O nome do método deve começar com `test_`
3. Use os métodos assert do unittest para verificar resultados
4. Documente o propósito do teste
5. Considere diferentes casos de teste (valores limite, casos especiais)
