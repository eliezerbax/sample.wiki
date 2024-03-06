<div class="container"> 
  <div style="margin-left: auto;">
   
  </div>
    
    <form [formGroup]="seloForm" (ngSubmit)="salvarEdicao()" class="form">
      
      <!-- Campo Nome como Dropdown -->
      <mat-form-field class="form-field">
        <mat-label>Nome</mat-label>
        <mat-select formControlName="nome">
          <mat-option value="Bronze">Bronze</mat-option>
          <mat-option value="Prata">Prata</mat-option>
          <mat-option value="Ouro">Ouro</mat-option>
        </mat-select>
        <!-- Mensagem de Erro para Nome -->
        <mat-error *ngIf="seloForm.get('nome')?.touched && seloForm.get('nome')?.errors?.['required']">
          O campo Nome é obrigatório.
        </mat-error>
      </mat-form-field>
  
      <!-- Campo Descrição como Textarea -->
      <mat-form-field class="form-field">
        <mat-label>Descrição</mat-label>
        <textarea matInput formControlName="descricao"></textarea>
      </mat-form-field>
  
      <mat-form-field class="form-field">
        <mat-label>Pontuação inicial</mat-label>
        <input matInput type="number" formControlName="valorScorreMinimo">
        <!-- Mensagem de Erro para Pontuação Inicial -->
        <mat-error *ngIf="seloForm.get('valorScorreMinimo')?.touched && seloForm.get('valorScorreMinimo')?.errors?.['required']">
          O campo valorScorreMinimo é obrigatório.
        </mat-error>
      </mat-form-field>
  
      <mat-form-field class="form-field">
        <mat-label>Pontuação final</mat-label>
        <input matInput type="number" formControlName="valorScorreMaximo">
        <!-- Mensagem de Erro para Pontuação Final -->
        <mat-error *ngIf="seloForm.get('valorScorreMaximo')?.touched && seloForm.get('valorScorreMaximo')?.errors?.['required']">
          O campo valorScorreMaximo é obrigatório.
        </mat-error>
      </mat-form-field>
      
      <dsc-button  label="Salvar" type="submit" ></dsc-button>
      <dsc-button  label="Voltar" variant="secondary" (click)="voltarParaListagem()">
    </dsc-button> 
    </form>
  </div>
  