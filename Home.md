import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { SelosService } from '../selos.service';
import { Selo } from '../models/selo';
import { FormBuilder, FormGroup, Validators } from '@angular/forms'; // Importação atualizada

@Component({
  selector: 'app-selo-edicao',
  templateUrl: './selo-edicao.component.html',
  styleUrls: ['./selo-edicao.component.scss']
})
export class SeloEdicaoComponent implements OnInit {
  selo: Selo = { id: 0, nome: '', descricao: '', pontuacaoInicial: 0, pontuacaoFinal: 0 };
  seloForm!: FormGroup;

  constructor(
    private route: ActivatedRoute, 
    private router: Router, 
    private selosService: SelosService, 
    private formBuilder: FormBuilder
  ) { }

  ngOnInit(): void {
    this.seloForm = this.formBuilder.group({
      id: [this.selo.id],
      nome: [this.selo.nome, Validators.required], // Campo obrigatório
      descricao: [this.selo.descricao],
      pontuacaoInicial: [this.selo.pontuacaoInicial, Validators.required], // Campo obrigatório
      pontuacaoFinal: [this.selo.pontuacaoFinal, Validators.required] // Campo obrigatório
    });

    const id = this.route.snapshot.params['id'];
    this.selosService.getSeloById(id).subscribe((selo) => {
      if(selo != null){
        this.selo = selo;
        this.seloForm.patchValue(selo);
      }      
    });
  }

  salvarEdicao(): void {
    if (this.seloForm.valid) {
      const updatedSelo = { ...this.selo, ...this.seloForm.value };
      this.selosService.updateSeloMock(updatedSelo).subscribe(() => {
        this.router.navigate(['/lista-selo']);
      });
    } else {
      // Aqui você pode adicionar lógica para lidar com a submissão de um formulário inválido,
      // como mostrar mensagens de erro ao usuário.
      console.log('Formulário inválido');
    }
  }

  voltarParaListagem() { 
    this.router.navigate(['/lista-selo']); 
  }
}
