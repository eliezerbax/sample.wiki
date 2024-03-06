 <div class="botoes-container">
      <dsc-button label="Salvar" type="submit"></dsc-button>
      <dsc-button label="Voltar" variant="secondary" (click)="voltarParaListagem()"></dsc-button> 
    </div>


.form {
  display: flex;
  flex-direction: column;
}

.botoes-container {
  display: flex;
  justify-content: flex-end; /* Alinha os itens à direita */
  gap: 10px; /* Espaçamento entre os botões */
}

/* Se necessário, ajuste a margem superior para posicionar os botões conforme desejado */
.botoes-container {
  margin-top: 20px;
}