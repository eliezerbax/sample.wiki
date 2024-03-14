private void processarBlocoExamesAnormais(Workbook workbook, Sheet sheet, RelatorioAnaliticoAnualDTO dados) {
    // Código anterior para preparação do cabeçalho, etc...

    dados.getConvocacaoByUnidadeOrganizacionalOcupacional().forEach((keyUO, uoValue) -> {
        uoValue.forEach((keySolicitacaoTipoExame, solicitacoesTipoExame) -> {
            solicitacoesTipoExame.forEach(solicitacaoTipoExame -> {
                processarSolicitacaoTipoExame(workbook, sheet, solicitacaoTipoExame);
            });
        });
    });
}

private void processarSolicitacaoTipoExame(Workbook workbook, Sheet sheet, SolicitacaoTipoExame solicitacaoTipoExame) {
    solicitacaoTipoExame.getResultados().forEach(results -> {
        Row row = sheet.createRow(sheet.getLastRowNum() + 1);
        preencherDadosSolicitacaoExame(workbook, sheet, row, solicitacaoTipoExame);
        preencherDadosResultadoExame(workbook, sheet, row, results, workbook);
    });
}

private void preencherDadosSolicitacaoExame(Workbook workbook, Sheet sheet, Row row, SolicitacaoTipoExame solicitacaoTipoExame) {
    // Exemplo para adicionar conteúdo de Empresa, adaptar para os outros campos
    adicionarConteudo(workbook, sheet, solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getCodigoSapEmpresa(), row, RelatorioAnaliticoAnualEnum.EMPRESA.getPosicao(), Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

    // Repita o processo para Matrícula, Chave, Nome, etc., adaptando os parâmetros conforme necessário
}

private void preencherDadosResultadoExame(Workbook workbook, Sheet sheet, Row row, ResultadoExame results, Workbook workbook) {
    // Adicionar conteúdo específico do resultado do exame, exemplo para Data de Realização
    CellStyle cellStyle = workbook.createCellStyle();
    cellStyle.setDataFormat(workbook.getCreationHelper().createDataFormat().getFormat("dd/MM/yyyy"));
    cellStyle.setAlignment(HorizontalAlignment.CENTER);
    adicionarBordas(cellStyle); // Supondo que você tenha um método para configurar as bordas

    DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
    PlanilhaUtil.criarCell(row, RelatorioAnaliticoAnualEnum.DATA_REALIZACAO.getPosicao(), cellStyle, results.getDataRealizacao().format(formatter));

    // Continue para os outros campos como Classificação
}

private void adicionarBordas(CellStyle cellStyle) {
    cellStyle.setBorderTop(BorderStyle.THIN);
    cellStyle.setBorderBottom(BorderStyle.THIN);
    cellStyle.setBorderLeft(BorderStyle.THIN);
    cellStyle.setBorderRight(BorderStyle.THIN);
}

// Supondo que você já tenha implementado o método adicionarConteudo, e o PlanilhaUtil.criarCell conforme o necessário.
