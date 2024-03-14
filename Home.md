private void processarBlocoExamesAnormais(Workbook workbook, Sheet sheet,
                                              RelatorioAnaliticoAnualDTO dados) {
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

        dados.getConvocacaoByUnidadeOrganizacionalOcupacional().keySet().stream().forEach(
                keyUO -> {

                    dados.getConvocacaoByUnidadeOrganizacionalOcupacional().get(keyUO).keySet().forEach(
                            keySolicitacaoTipoExame -> {

                                dados.getConvocacaoByUnidadeOrganizacionalOcupacional().get(
                                        keyUO).get(keySolicitacaoTipoExame).forEach(solicitacaoTipoExame ->{

                                    solicitacaoTipoExame.getResultados().forEach(results -> {
                                        row = sheet.createRow(row.getRowNum() + 1);

                                        //Empresa
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getCodigoSapEmpresa()), row,
                                                RelatorioAnaliticoAnualEnum.EMPRESA.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Matrícula
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getMatricula()), row,
                                                RelatorioAnaliticoAnualEnum.MATRICULA.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Chave
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getViewForcaTrabalho().getChave()), row,
                                                RelatorioAnaliticoAnualEnum.CHAVE.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Nome
                                        sheet.setColumnWidth(RelatorioAnaliticoAnualEnum.NOME.getPosicao(), 7500);
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getViewForcaTrabalho().getNomePessoaFisicaCompleto()), row,
                                                RelatorioAnaliticoAnualEnum.NOME.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Imovel
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getViewForcaTrabalho().getNomeImovelSubAreaRH()), row,
                                                RelatorioAnaliticoAnualEnum.IMOVEL.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Lotacao
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getViewForcaTrabalho().getSiglaUnidadeOrganizacional()), row,
                                                RelatorioAnaliticoAnualEnum.LOTACAO.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Cargo
                                        sheet.setColumnWidth(RelatorioAnaliticoAnualEnum.CARGO.getPosicao(), 5000);
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getViewForcaTrabalho().getNomeCargo()), row,
                                                RelatorioAnaliticoAnualEnum.CARGO.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Função
                                        String valorFuncao = solicitacaoTipoExame.getSolicitacaoExameComplementar().getConvocacao().getViewForcaTrabalho().getNomeFuncao();
                                        valorFuncao = (valorFuncao != null) ? valorFuncao : "";

                                        adicionarConteudo(workbook, sheet, valorFuncao, row,
                                                RelatorioAnaliticoAnualEnum.FUNCAO.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Exame
                                        adicionarConteudo(workbook, sheet, String.valueOf(solicitacaoTipoExame.getNomeExame()), row,
                                                RelatorioAnaliticoAnualEnum.EXAME_COMPLEMENTAR.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);

                                        //Data
                                        CellStyle cellStyle = workbook.createCellStyle();
                                        cellStyle.setDataFormat(workbook.getCreationHelper().createDataFormat().getFormat("dd/MM/yyyy"));

                                        cellStyle.setAlignment(HorizontalAlignment.CENTER);

                                        cellStyle.setBorderTop(BorderStyle.THIN);
                                        cellStyle.setBorderBottom(BorderStyle.THIN);
                                        cellStyle.setBorderLeft(BorderStyle.THIN);
                                        cellStyle.setBorderRight(BorderStyle.THIN);

                                        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");

                                        PlanilhaUtil.criarCell(row, RelatorioAnaliticoAnualEnum.DATA_REALIZACAO.getPosicao(),
                                                cellStyle, results.getDataRealizacao().format(formatter));
                                        sheet.setColumnWidth(RelatorioAnaliticoAnualEnum.DATA_REALIZACAO.getPosicao(), 3000);

                                        //Classificação
                                        adicionarConteudo(workbook, sheet, String.valueOf(results.getClassificacao()), row,
                                                RelatorioAnaliticoAnualEnum.CLASSIFICACAO_EXAME.getPosicao(),
                                                Font.COLOR_NORMAL, HorizontalAlignment.CENTER);
                                    });
                                });
                            });
                });
    }