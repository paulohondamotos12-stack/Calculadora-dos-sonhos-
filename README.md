# Calculadora-dos-sonhos-
Sua calculadora dos sonhos 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Sonhos - Consórcio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .input-card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            margin-bottom: 30px;
        }

        .input-card h2 {
            color: #333;
            margin-bottom: 25px;
            font-size: 1.8rem;
        }

        .input-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 25px;
        }

        .input-group {
            display: flex;
            flex-direction: column;
        }

        .input-group label {
            color: #555;
            font-weight: 600;
            margin-bottom: 8px;
            font-size: 0.95rem;
        }

        .input-group input {
            padding: 12px 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .input-group input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .input-hint {
            font-size: 0.85rem;
            color: #888;
            margin-top: 5px;
        }

        .btn-calcular {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.1rem;
            font-weight: 600;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
        }

        .btn-calcular:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
        }

        .btn-calcular:active {
            transform: translateY(0);
        }

        .results-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .result-card {
            background: white;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            border-top: 5px solid;
            transition: transform 0.3s;
        }

        .result-card:hover {
            transform: translateY(-5px);
        }

        .result-card.poupanca {
            border-top-color: #10b981;
        }

        .result-card.financiamento {
            border-top-color: #ef4444;
        }

        .result-card.consorcio {
            border-top-color: #6366f1;
            box-shadow: 0 10px 40px rgba(99, 102, 241, 0.3);
        }

        .result-card h3 {
            font-size: 1.5rem;
            margin-bottom: 20px;
            color: #333;
        }

        .result-item {
            margin-bottom: 15px;
        }

        .result-label {
            font-size: 0.9rem;
            color: #666;
            margin-bottom: 3px;
        }

        .result-value {
            font-size: 1.3rem;
            font-weight: 700;
            color: #333;
        }

        .result-obs {
            font-size: 0.8rem;
            color: #999;
        }

        .highlight-box {
            background: #f0f9ff;
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
        }

        .highlight-box.economia {
            background: #ede9fe;
        }

        .highlight-box strong {
            color: #6366f1;
            font-size: 1.2rem;
        }

        .melhor-para {
            background: #f9fafb;
            padding: 12px;
            border-radius: 8px;
            font-size: 0.9rem;
            color: #555;
            margin-top: 15px;
            border-left: 3px solid #6366f1;
        }

        .analysis-card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }

        .analysis-card h2 {
            color: #333;
            margin-bottom: 20px;
            font-size: 1.8rem;
        }

        .analysis-box {
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 15px;
            line-height: 1.6;
        }

        .analysis-box.blue {
            background: #eff6ff;
            border-left: 4px solid #3b82f6;
        }

        .analysis-box.green {
            background: #f0fdf4;
            border-left: 4px solid #22c55e;
        }

        .analysis-box.yellow {
            background: #fffbeb;
            border-left: 4px solid #f59e0b;
        }

        .analysis-box h4 {
            color: #333;
            margin-bottom: 10px;
            font-size: 1.1rem;
        }

        .analysis-box ul {
            margin-left: 20px;
            margin-top: 10px;
        }

        .analysis-box li {
            margin-bottom: 5px;
        }

        .footer {
            text-align: center;
            color: white;
            margin-top: 40px;
            opacity: 0.9;
        }

        #results {
            display: none;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }

            .input-grid {
                grid-template-columns: 1fr;
            }

            .results-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header -->
        <div class="header">
            <h1>🧮 Calculadora de Sonhos</h1>
            <p>Compare as melhores opções para realizar seu objetivo</p>
        </div>

        <!-- Input Card -->
        <div class="input-card">
            <h2>Planeje seu sonho</h2>
            <div class="input-grid">
                <div class="input-group">
                    <label for="credito">Qual o valor do seu objetivo?</label>
                    <input type="number" id="credito" value="200000" placeholder="Ex: 200000">
                    <span class="input-hint" id="creditoFormatado">R$ 200.000,00</span>
                </div>

                <div class="input-group">
                    <label for="parcela">Quanto você pode pagar por mês?</label>
                    <input type="number" id="parcela" value="2000" placeholder="Ex: 2000">
                    <span class="input-hint" id="parcelaFormatada">R$ 2.000,00</span>
                </div>

                <div class="input-group">
                    <label for="prazo">Em quantos meses? (consórcio/financiamento)</label>
                    <input type="number" id="prazo" value="60" placeholder="Ex: 60">
                    <span class="input-hint" id="prazoFormatado">60 meses = 5.0 anos</span>
                </div>

                <div class="input-group">
                    <label for="taxa">Taxa administrativa do consórcio (%)</label>
                    <input type="number" step="0.01" id="taxa" value="0.30" placeholder="Ex: 0.30">
                    <span class="input-hint">Típico: 0.20% a 0.35%</span>
                </div>
            </div>

            <center>
                <button class="btn-calcular" onclick="calcular()">✨ Calcular Agora</button>
            </center>
        </div>

        <!-- Results -->
        <div id="results">
            <div class="results-grid">
                <!-- Poupança -->
                <div class="result-card poupanca">
                    <h3>💰 Poupança</h3>
                    <div class="result-item">
                        <div class="result-label">Tempo necessário</div>
                        <div class="result-value" id="poupancaTempo">-</div>
                        <div class="result-obs" id="poupancaMeses">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Total investido</div>
                        <div class="result-value" id="poupancaTotal">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Parcela mensal</div>
                        <div class="result-value" id="poupancaParcela">-</div>
                    </div>
                    <div class="melhor-para">
                        <strong>Melhor para:</strong><br>
                        Quem tem disciplina e pode esperar mais tempo
                    </div>
                </div>

                <!-- Financiamento -->
                <div class="result-card financiamento">
                    <h3>📈 Financiamento</h3>
                    <div class="result-item">
                        <div class="result-label">Prazo</div>
                        <div class="result-value" id="financiamentoTempo">-</div>
                        <div class="result-obs" id="financiamentoMeses">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Total a pagar</div>
                        <div class="result-value" style="color: #ef4444;" id="financiamentoTotal">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Parcela mensal</div>
                        <div class="result-value" id="financiamentoParcela">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Juros totais</div>
                        <div class="result-value" style="color: #ef4444;" id="financiamentoJuros">-</div>
                    </div>
                    <div class="melhor-para">
                        <strong>Melhor para:</strong><br>
                        Urgência e crédito aprovado
                    </div>
                </div>

                <!-- Consórcio -->
                <div class="result-card consorcio">
                    <h3>🧮 Consórcio</h3>
                    <div class="result-item">
                        <div class="result-label">Prazo total</div>
                        <div class="result-value" id="consorcioTempo">-</div>
                        <div class="result-obs" id="consorcioContemplacao">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Total a pagar</div>
                        <div class="result-value" style="color: #6366f1;" id="consorcioTotal">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Parcela mensal</div>
                        <div class="result-value" id="consorcioParcela">-</div>
                    </div>
                    <div class="result-item">
                        <div class="result-label">Taxa administrativa</div>
                        <div class="result-value" id="consorcioTaxa">-</div>
                    </div>
                    <div class="highlight-box economia">
                        <strong>💰 ECONOMIA:</strong><br>
                        <span id="consorcioEconomia" style="font-size: 1.4rem; color: #6366f1; font-weight: 700;">-</span><br>
                        <small>vs. financiamento</small>
                    </div>
                    <div class="melhor-para">
                        <strong>Melhor para:</strong><br>
                        Planejamento e economia inteligente
                    </div>
                </div>
            </div>

            <!-- Analysis -->
            <div class="analysis-card">
                <h2>📊 Análise Comparativa</h2>

                <div class="analysis-box blue">
                    <h4>💰 Economia com Consórcio:</h4>
                    <p id="analiseEconomia">-</p>
                </div>

                <div class="analysis-box green">
                    <h4>💚 Poupança vs Consórcio:</h4>
                    <p id="analisePoupanca">-</p>
                </div>

                <div class="analysis-box yellow">
                    <h4>⚠️ Importante saber:</h4>
                    <ul>
                        <li>Consórcio não tem juros, apenas taxa administrativa</li>
                        <li>Você pode ser contemplado antes do prazo médio com lances</li>
                        <li>Financiamento é imediato, mas muito mais caro no longo prazo</li>
                        <li>Poupança exige disciplina e pode sofrer com imprevistos</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <div class="footer">
            <p>💡 Esta calculadora é uma ferramenta educativa. Os valores são estimativas baseadas em médias de mercado.</p>
            <p style="margin-top: 10px;">Consulte um especialista para análise personalizada do seu caso.</p>
        </div>
    </div>

    <script>
        // Formatar valores em tempo real
        document.getElementById('credito').addEventListener('input', function() {
            document.getElementById('creditoFormatado').textContent = formatarMoeda(this.value);
        });

        document.getElementById('parcela').addEventListener('input', function() {
            document.getElementById('parcelaFormatada').textContent = formatarMoeda(this.value);
        });

        document.getElementById('prazo').addEventListener('input', function() {
            const meses = parseFloat(this.value) || 0;
            document.getElementById('prazoFormatado').textContent = `${meses} meses = ${(meses/12).toFixed(1)} anos`;
        });

        function formatarMoeda(valor) {
            return new Intl.NumberFormat('pt-BR', {
                style: 'currency',
                currency: 'BRL'
            }).format(valor || 0);
        }

        function calcular() {
            const credito = parseFloat(document.getElementById('credito').value) || 0;
            const parcela = parseFloat(document.getElementById('parcela').value) || 0;
            const prazo = parseInt(document.getElementById('prazo').value) || 0;
            const taxa = parseFloat(document.getElementById('taxa').value) || 0;

            if (credito <= 0 || parcela <= 0 || prazo <= 0) {
                alert('Por favor, preencha todos os campos com valores válidos!');
                return;
            }

            // CÁLCULO POUPANÇA
            const taxaPoupanca = 0.005; // 0.5% ao mês
            let saldoPoupanca = 0;
            let mesesPoupanca = 0;

            while (saldoPoupanca < credito && mesesPoupanca < 600) {
                saldoPoupanca = saldoPoupanca * (1 + taxaPoupanca) + parcela;
                mesesPoupanca++;
            }

            const totalPoupanca = parcela * mesesPoupanca;

            // CÁLCULO FINANCIAMENTO
            const taxaFinanciamento = 0.012; // 1.2% ao mês
            const parcelaFinanciamento = credito * (taxaFinanciamento * Math.pow(1 + taxaFinanciamento, prazo)) / 
                                        (Math.pow(1 + taxaFinanciamento, prazo) - 1);
            const totalFinanciamento = parcelaFinanciamento * prazo;
            const jurosFinanciamento = totalFinanciamento - credito;

            // CÁLCULO CONSÓRCIO
            const taxaAdm = credito * (taxa / 100);
            const totalConsorcio = credito + taxaAdm;
            const parcelaConsorcio = totalConsorcio / prazo;
            const contemplacaoMedia = Math.round(prazo * 0.4);
            const economia = totalFinanciamento - totalConsorcio;
            const percEconomia = (economia / totalFinanciamento) * 100;

            // ATUALIZAR POUPANÇA
            document.getElementById('poupancaTempo').textContent = `${(mesesPoupanca/12).toFixed(1)} anos`;
            document.getElementById('poupancaMeses').textContent = `(${mesesPoupanca} meses)`;
            document.getElementById('poupancaTotal').textContent = formatarMoeda(totalPoupanca);
            document.getElementById('poupancaParcela').textContent = formatarMoeda(parcela);

            // ATUALIZAR FINANCIAMENTO
            document.getElementById('financiamentoTempo').textContent = `${(prazo/12).toFixed(1)} anos`;
            document.getElementById('financiamentoMeses').textContent = `(${prazo} meses)`;
            document.getElementById('financiamentoTotal').textContent = formatarMoeda(totalFinanciamento);
            document.getElementById('financiamentoParcela').textContent = formatarMoeda(parcelaFinanciamento);
            document.getElementById('financiamentoJuros').textContent = formatarMoeda(jurosFinanciamento);

            // ATUALIZAR CONSÓRCIO
            document.getElementById('consorcioTempo').textContent = `${(prazo/12).toFixed(1)} anos`;
            document.getElementById('consorcioContemplacao').textContent = `Contemplação média: ${contemplacaoMedia} meses`;
            document.getElementById('consorcioTotal').textContent = formatarMoeda(totalConsorcio);
            document.getElementById('consorcioParcela').textContent = formatarMoeda(parcelaConsorcio);
            document.getElementById('consorcioTaxa').textContent = formatarMoeda(taxaAdm);
            document.getElementById('consorcioEconomia').textContent = formatarMoeda(economia);

            // ANÁLISE
            document.getElementById('analiseEconomia').textContent = 
                `Comparado ao financiamento, você economiza ${formatarMoeda(economia)} escolhendo o consórcio. Isso representa ${percEconomia.toFixed(1)}% de economia!`;

            const textoPoupanca = mesesPoupanca < contemplacaoMedia
                ? `A poupança pode ser mais rápida (${(mesesPoupanca/12).toFixed(1)} anos), mas exige disciplina total. No consórcio, você tem contemplação média em ${(contemplacaoMedia/12).toFixed(1)} anos e ainda pode dar lances.`
                : `O consórcio oferece contemplação média em ${(contemplacaoMedia/12).toFixed(1)} anos, mais rápido que juntar pela poupança (${(mesesPoupanca/12).toFixed(1)} anos).`;

            document.getElementById('analisePoupanca').textContent = textoPoupanca;

            // Mostrar resultados
            document.getElementById('results').style.display = 'block';

            // Scroll suave até os resultados
            document.getElementById('results').scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
    </script>
</body>
</html>
