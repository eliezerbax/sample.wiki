private void processarBlocoExamesAnormais(Workbook workbook, Sheet sheet, RelatorioAnaliticoAnualDTO dados) {
        List<RelatorioAnaliticoAnualEnum> headerExamesComplementares = Arrays.asList(
                new RelatorioAnaliticoAnualEnum[] {RelatorioAnaliticoAnualEnum.LISTA_NOMINAL});
        row = sheet.createRow(0);

        int lastRowNum = row.getRowNum();

        adicionarCabecalho(workbook, sheet, row, headerExamesComplementares, IndexedColors.GREY_40_PERCENT);

        cellRangeAddress = new CellRangeAddress(lastRowNum, lastRowNum,
                RelatorioAnaliticoAnualEnum.LISTA_NOMINAL.getPosicao(), 10);
        sheet.addMergedRegion(cellRangeAddress);
        adicionarBordasEmCelulasMergeadas(cellRangeAddress, sheet);

        List<RelatorioAnaliticoAnualEnum> subHeaderExameClinico = Arrays.asList(new RelatorioAnaliticoAnualEnum[] {
                RelatorioAnaliticoAnualEnum.EMPRESA,
                RelatorioAnaliticoAnualEnum.MATRICULA,
                RelatorioAnaliticoAnualEnum.CHAVE,
                RelatorioAnaliticoAnualEnum.NOME,
                RelatorioAnaliticoAnualEnum.IMOVEL,
                RelatorioAnaliticoAnualEnum.LOTACAO,
                RelatorioAnaliticoAnualEnum.CARGO,
                RelatorioAnaliticoAnualEnum.FUNCAO,
                RelatorioAnaliticoAnualEnum.EXAME_COMPLEMENTAR,
                RelatorioAnaliticoAnualEnum.DATA_REALIZACAO,
                RelatorioAnaliticoAnualEnum.CLASSIFICACAO_EXAME});

        row = sheet.createRow(row.getRowNum() + 1);
        adicionarCabecalho(workbook, sheet, row, subHeaderExameClinico, IndexedColors.GREY_25_PERCENT);

        dados.getConvocacaoByUnidadeOrganizacionalOcupacional().forEach((keyUO, uoValue) -> {
            uoValue.forEach((keySolicitacaoTipoExame, SolicitacaoTipoExameComplementar) -> {
                SolicitacaoTipoExameComplementar.forEach(sol -> {
                    processarSolicitacaoTipoExame(workbook, sheet, sol);
                });
            });
        });
    }

    private void preencherDadosSolicitacaoExame(Workbook workbook, Sheet sheet, Row row, SolicitacaoTipoExameComplementar solicitacaoTipoExame) {        
        adicionarConteudo(workbook, sheet, solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getCodigoSapEmpresa(), row, RelatorioAnaliticoAnualEnum.EMPRESA.getPosicao(), Font.COLOR_NORMAL, HorizontalAlignment.CENTER);            
    }

    private void processarSolicitacaoTipoExame(Workbook workbook, Sheet sheet, SolicitacaoTipoExameComplementar solicitacaoTipoExame) {
        solicitacaoTipoExame.getResultados().forEach(results -> {
            Row row = sheet.createRow(sheet.getLastRowNum() + 1);
            preencherDadosSolicitacaoExame(workbook, sheet, row, solicitacaoTipoExame);
            preencherDadosResultadoExame(workbook, sheet, row, results, workbook);
        });
    }

    private void preencherDadosResultadoExame(Workbook workbook, Sheet sheet, Row row, ResultadoExame results, Workbook workbook) {
    
        CellStyle cellStyle = workbook.createCellStyle();
        cellStyle.setDataFormat(workbook.getCreationHelper().createDataFormat().getFormat("dd/MM/yyyy"));
        cellStyle.setAlignment(HorizontalAlignment.CENTER);
        adicionarBordas(cellStyle); 
    
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        PlanilhaUtil.criarCell(row, RelatorioAnaliticoAnualEnum.DATA_REALIZACAO.getPosicao(), cellStyle, results.getDataRealizacao().format(formatter));
    
    }

    private void adicionarBordas(CellStyle cellStyle) {
        cellStyle.setBorderTop(BorderStyle.THIN);
        cellStyle.setBorderBottom(BorderStyle.THIN);
        cellStyle.setBorderLeft(BorderStyle.THIN);
        cellStyle.setBorderRight(BorderStyle.THIN);
    }